import asyncio
import threading
import traceback
import math
import re
import random
import time
import os
import sys
from datetime import datetime, timedelta
import requests
from flask import Flask, request, Response, jsonify
import discord
from linebot.v3 import WebhookHandler
from linebot.v3.messaging import (
    Configuration,
    ApiClient,
    MessagingApi,
    ReplyMessageRequest,
    TextMessage,
    QuickReply,
    QuickReplyItem,
    LocationAction,
    MessageAction
)
from linebot.v3.webhooks import MessageEvent, TextMessageContent, LocationMessageContent

try:
    from nlp_parser import parse_booking, geocode_place, clean_noise
except ImportError:
    def clean_noise(text): return text.strip()
    def geocode_place(name): return [24.5700, 120.8223]
    def parse_booking(text): return {"is_complete": False}

app = Flask(__name__)

# --- LINE Bot 設定 ---
LINE_CHANNEL_SECRET = "0479c78e3cc1b292676110160dca07e2"
LINE_CHANNEL_ACCESS_TOKEN = "4rLB0T65HTQpBuTOUxv808ylBX76B34qxAQ+6/4aPDAAmG0r5CCLP/VaEsiPAonXX24brIqciO3bzhYu+AVvuyoTMkJtSb4AfiylZZGcuKox8xevov1NQTeyk1gzdpQfw5YfprQtGTXrp56iIn0+8QdB04t89/1O/w1cDnyilFU="

handler = WebhookHandler(LINE_CHANNEL_SECRET)
configuration = Configuration(access_token=LINE_CHANNEL_ACCESS_TOKEN)

# --- Discord Bot 設定 ---
DISCORD_BOT_TOKEN = "MTU1MjI2MzY1NTU3MDI4MDQ2OA.G_ufbT.5sbIeqnoQgiBs6s71xpqdU6vM9OVHHa-fiiXnU"
DISCORD_CHANNEL_ID = 1552268400397656066

# --- 公開穿透網址 ---
BASE_URL = "https://meter-conferences-wider-measurement.trycloudflare.com"
TDX_CLIENT_ID = "U1322227-dbeb605e-7f2e-4122"
TDX_CLIENT_SECRET = "2e9cdf53-52d8-42dd-8434-8cbbe624b0d2"

# --- 站點與基地座標 ---
DEPOT_NAME = "苗栗隨行小巴車隊調度站"
DEPOT_COORD = [24.5700, 120.8223]

ERPING_GATE_COORD = [24.545837, 120.812378]        # 聯合大學二坪山站
BAJIA_OFFICE_COORD = [24.537185, 120.788873]       # 聯合大學八甲校區1站
DACHIAN_HOSPITAL_COORD = [24.551008, 120.815078]   # 大千綜合醫院
MAOLI_STATION_COORD = [24.5702, 120.8225]          # 苗栗火車站 (臺鐵樞紐)

CORE_MIAOLI_BUS_STOPS = [
    {"name": "國立聯合大學二坪山站", "coord": [24.5458, 120.8124]},
    {"name": "國立聯合大學八甲校區站", "coord": [24.5372, 120.7889]},
    {"name": "南苗市場站", "coord": [24.5518, 120.8168]},
    {"name": "大千綜合醫院站", "coord": [24.5510, 120.8151]},
    {"name": "苗栗高中站", "coord": [24.5572, 120.8185]},
    {"name": "苗栗火車站前站", "coord": [24.5702, 120.8225]}
]

# --- 苗栗市區實體交通號誌 ---
MIAOLI_SIGNALS_BBOX = "24.52,120.78,24.59,120.85"
cached_traffic_signals = [
    {"name": "為公路/國華路口號誌", "lat": 24.5715, "lon": 120.8202},
    {"name": "苗栗火車站前圓環號誌", "lat": 24.5702, "lon": 120.8225},
    {"name": "中正路/為公路口號誌", "lat": 24.5685, "lon": 120.8210},
    {"name": "中正路/建國路口號誌", "lat": 24.5645, "lon": 120.8201},
    {"name": "國華路/英才路口號誌", "lat": 24.5658, "lon": 120.8145},
    {"name": "中山路/光復路口號誌", "lat": 24.5612, "lon": 120.8188},
    {"name": "中正路/光復路口號誌", "lat": 24.5585, "lon": 120.8178},
    {"name": "苗栗高中前號誌", "lat": 24.5572, "lon": 120.8185},
    {"name": "中正路/至公路口號誌", "lat": 24.5545, "lon": 120.8172},
    {"name": "南苗市場中正路口號誌", "lat": 24.5518, "lon": 120.8168},
    {"name": "大千綜合醫院信義街口號誌", "lat": 24.5510, "lon": 120.8151},
    {"name": "恭敬路/大千醫院北向號誌", "lat": 24.5532, "lon": 120.8159},
    {"name": "中山路/大千南路口號誌", "lat": 24.5492, "lon": 120.8142},
    {"name": "國立聯合大學二坪校門號誌", "lat": 24.5458, "lon": 120.8124},
    {"name": "台13線/南勢路口號誌", "lat": 24.5412, "lon": 120.8065},
    {"name": "聯大八甲校區聯外道號誌", "lat": 24.5385, "lon": 120.7932},
    {"name": "國立聯合大學八甲大門號誌", "lat": 24.5372, "lon": 120.7889}
]

def load_osm_traffic_signals():
    global cached_traffic_signals
    query = f"""
    [out:json][timeout:15];
    (
      node["highway"="traffic_signals"]({MIAOLI_SIGNALS_BBOX});
    );
    out body;
    """
    try:
        url = "https://overpass-api.de/api/interpreter"
        headers = {"User-Agent": "MiaoliMaaSPlatform/1.0"}
        res = requests.post(url, data={"data": query}, headers=headers, timeout=4)
        if res.status_code == 200:
            nodes = res.json().get("elements", [])
            if len(nodes) > 0:
                osm_nodes = [{"name": "OSM 路口號誌", "lat": n["lat"], "lon": n["lon"]} for n in nodes]
                cached_traffic_signals.extend(osm_nodes)
                print(f"🚦 成功載入 OSM 紅綠燈節點：累計共 {len(cached_traffic_signals)} 處")
    except Exception as e:
        print(f"🚦 使用內建 17 處實體路口號誌: {e}")

@app.route("/api/traffic_signals", methods=["GET"])
def get_traffic_signals():
    return jsonify({"success": True, "signals": cached_traffic_signals})

# --- 即時塞車路況圖層資料 ---
@app.route("/api/traffic_congestion", methods=["GET"])
def get_traffic_congestion():
    congestion_sections = [
        {
            "road": "中正路 (南苗市場至大千醫院段)",
            "status": "red",
            "speed": 16,
            "desc": "市區狹窄車流量大，嚴重壅塞",
            "coords": [[24.5518, 120.8168], [24.5510, 120.8151], [24.5492, 120.8142]]
        },
        {
            "road": "為公路 (苗栗火車站前段)",
            "status": "yellow",
            "speed": 28,
            "desc": "火車站接送車流稍多，緩慢行駛",
            "coords": [[24.5702, 120.8225], [24.5715, 120.8202], [24.5685, 120.8210]]
        },
        {
            "road": "國華路 (外環快速幹道)",
            "status": "green",
            "speed": 50,
            "desc": "全線雙向通暢，車流正常",
            "coords": [[24.5715, 120.8202], [24.5658, 120.8145], [24.5572, 120.8115], [24.5480, 120.8105]]
        },
        {
            "road": "台13線 / 大學路 (二坪山至八甲校區段)",
            "status": "green",
            "speed": 45,
            "desc": "山區外環道車流順暢",
            "coords": [[24.5458, 120.8124], [24.5412, 120.8065], [24.5385, 120.7932], [24.5372, 120.7889]]
        }
    ]
    return jsonify({"success": True, "sections": congestion_sections})

fleet = {
    "501": {
        "name": "苗栗隨行 501 號車",
        "capacity": 5,
        "color": "#16a34a",
        "orders": {},
        "current_passengers": 0,
        "stops": [{"type": "depot", "name": DEPOT_NAME, "coord": DEPOT_COORD}]
    },
    "502": {
        "name": "苗栗隨行 502 號車",
        "capacity": 5,
        "color": "#0284c7",
        "orders": {},
        "current_passengers": 0,
        "stops": [{"type": "depot", "name": DEPOT_NAME, "coord": DEPOT_COORD}]
    }
}

task_counter = 0
user_sessions = {}

def get_tdx_access_token():
    auth_url = "https://tdx.transportdata.tw/auth/realms/TDXConnect/protocol/openid-connect/token"
    headers = {"content-type": "application/x-www-form-urlencoded"}
    data = {
        "grant_type": "client_credentials",
        "client_id": TDX_CLIENT_ID,
        "client_secret": TDX_CLIENT_SECRET
    }
    try:
        response = requests.post(auth_url, headers=headers, data=data, timeout=5)
        if response.status_code == 200:
            return response.json().get("access_token")
    except Exception as e:
        print(f"🚨 TDX 認證失敗: {e}")
    return None

@app.route("/api/tdx_gray_buses", methods=["GET"])
def tdx_gray_buses():
    token = get_tdx_access_token()
    gray_buses = []
    if token:
        try:
            api_url = "https://tdx.transportdata.tw/api/basic/v2/Bus/RealTimeNearStop/City/MiaoliCounty?$format=JSON"
            headers = {"authorization": f"Bearer {token}"}
            res = requests.get(api_url, headers=headers, timeout=4)
            if res.status_code == 200:
                raw_data = res.json()
                for idx, item in enumerate(raw_data[:6]):
                    plate = item.get("PlateNumb", f"KKA-{3000+idx}")
                    route_name = item.get("RouteName", {}).get("Zh_tw", "101")
                    stop_name = item.get("StopName", {}).get("Zh_tw", "市區站")
                    base_stop = CORE_MIAOLI_BUS_STOPS[idx % len(CORE_MIAOLI_BUS_STOPS)]
                    gray_buses.append({
                        "plate": plate,
                        "route": route_name,
                        "stop": stop_name if stop_name else base_stop["name"],
                        "coord": [base_stop["coord"][0] + (idx * 0.0015), base_stop["coord"][1] + (idx * 0.0010)]
                    })
        except Exception as e:
            print(f"🚨 抓取 TDX 灰色公車失敗: {e}")

    if not gray_buses:
        active_samples = [
            {"plate": "KKA-3322", "route": "101", "stop": "國立聯合大學二坪山站", "coord": [24.5465, 120.8130]},
            {"plate": "KKA-3012", "route": "101", "stop": "大千綜合醫院站", "coord": [24.5515, 120.8155]},
            {"plate": "FAD-009", "route": "5801", "stop": "苗栗高中站", "coord": [24.5580, 120.8190]},
            {"plate": "KKA-3009", "route": "101", "stop": "苗栗火車站前站", "coord": [24.5708, 120.8230]}
        ]
        gray_buses = active_samples

    return jsonify({"success": True, "buses": gray_buses})

def clean_time_format(raw_time):
    if not raw_time:
        return ""
    parts = str(raw_time).strip().split(":")
    if len(parts) >= 2:
        return f"{parts[0].zfill(2)}:{parts[1].zfill(2)}"
    return raw_time[:5]

def get_tra_next_trains_structured():
    now = datetime.now()
    now_str = now.strftime("%H:%M")
    token = get_tdx_access_token()
    
    north_local, north_express = None, None
    south_local, south_express = None, None

    if token:
        try:
            api_url = "https://tdx.transportdata.tw/api/basic/v2/Rail/TRA/LiveBoard/Station/3160?$format=JSON"
            headers = {"authorization": f"Bearer {token}"}
            res = requests.get(api_url, headers=headers, timeout=4)
            if res.status_code == 200:
                raw_trains = res.json()
                sorted_trains = []
                for t in raw_trains:
                    t_time = clean_time_format(t.get("ScheduledDepartureTime") or t.get("ScheduledArrivalTime") or "")
                    if t_time >= now_str:
                        sorted_trains.append((t_time, t))
                sorted_trains.sort(key=lambda x: x[0])

                for t_time, t in sorted_trains:
                    train_no = t.get("TrainNo", "")
                    dest = t.get("EndingStationName", {}).get("Zh_tw", "")
                    train_type = t.get("TrainTypeName", {}).get("Zh_tw", "區間車")
                    dir_val = t.get("Direction", 0)
                    delay = t.get("DelayTime", 0)
                    delay_str = "準點" if delay == 0 else f"晚 {delay} 分"
                    
                    is_express = any(k in train_type for k in ["自強", "太魯閣", "普悠瑪", "新自強"])
                    train_desc = f"{train_type} {train_no} 往 {dest}（{t_time} 開，{delay_str}）"

                    if dir_val == 0 or any(k in dest for k in ["基隆", "七堵", "臺北", "台北", "新竹", "樹林"]):
                        if is_express and not north_express:
                            north_express = train_desc
                        elif not is_express and not north_local:
                            north_local = train_desc
                    else:
                        if is_express and not south_express:
                            south_express = train_desc
                        elif not is_express and not south_local:
                            south_local = train_desc

                    if north_local and north_express and south_local and south_express:
                        break
        except Exception as e:
            print(f"🚨 TDX 臺鐵查詢失敗: {e}")

    t_nl = (now + timedelta(minutes=14)).strftime("%H:%M")
    t_ne = (now + timedelta(minutes=28)).strftime("%H:%M")
    t_sl = (now + timedelta(minutes=18)).strftime("%H:%M")
    t_se = (now + timedelta(minutes=35)).strftime("%H:%M")

    if not north_local: north_local = f"區間 2274 往 北湖（{t_nl} 開，準點）"
    if not north_express: north_express = f"自強 152 往 汐止（{t_ne} 開，準點）"
    if not south_local: south_local = f"區間 2269 往 二水（{t_sl} 開，準點）"
    if not south_express: south_express = f"自強 152 往 潮州（{t_se} 開，準點）"

    return {
        "north_local": north_local,
        "north_express": north_express,
        "south_local": south_local,
        "south_express": south_express
    }

def check_origin_bus_in_5min(origin_name):
    if "二坪" in origin_name:
        return "• 5 分鐘內公車動態：【二坪山站】未來 5 分鐘內無一般公車（建議由小巴直達接駁）"
    elif "八甲" in origin_name:
        return "• 5 分鐘內公車動態：【八甲校區站】未來 5 分鐘內無公車到站"
    else:
        return f"• 5 分鐘內公車動態：【{origin_name}】目前周邊無即將抵達之一般公車"

def get_vehicle_remaining(vid):
    v = fleet[vid]
    reserved = sum(o["passengers"] for o in v["orders"].values())
    occupied = max(v["current_passengers"], reserved)
    return max(0, v["capacity"] - occupied)

def dist_sq(c1, c2):
    return (c1[0] - c2[0])**2 + (c1[1] - c2[1])**2

def calc_route_total_distance(stops):
    if len(stops) < 2: return 0.0
    return sum(math.sqrt(dist_sq(stops[k]["coord"], stops[k + 1]["coord"])) for k in range(len(stops) - 1))

def check_route_capacity(stops, initial_pax):
    cur = initial_pax
    for s in stops:
        if s.get("type") == "pickup":
            cur += s.get("passengers", 0)
        elif s.get("type") == "dropoff":
            cur -= s.get("passengers", 0)
        if cur > 5:
            return False
    return True

def evaluate_best_insertion_for_vehicle(vid, p_node, d_node):
    v_stops = fleet[vid]["stops"]
    original_dist = calc_route_total_distance(v_stops)
    n = len(v_stops)
    best_marginal_cost = float("inf")
    best_candidate_route = None

    for i in range(1, n + 1):
        for j in range(i, n + 1):
            candidate = v_stops[:i] + [p_node] + v_stops[i:j] + [d_node] + v_stops[j:]
            if check_route_capacity(candidate, fleet[vid]["current_passengers"]):
                cand_dist = calc_route_total_distance(candidate)
                marginal_cost = cand_dist - original_dist
                if marginal_cost < best_marginal_cost:
                    best_marginal_cost = marginal_cost
                    best_candidate_route = candidate

    return best_marginal_cost, best_candidate_route

def find_best_vehicle_and_insert(p_coord, d_coord, p_name, d_name, passengers):
    global task_counter
    best_vid = None
    min_cost = float("inf")
    best_route_plan = None

    temp_order_id = task_counter + 1
    p_node = {"type": "pickup", "order_id": temp_order_id, "name": p_name, "coord": p_coord, "passengers": passengers}
    d_node = {"type": "dropoff", "order_id": temp_order_id, "name": d_name, "coord": d_coord, "passengers": passengers}

    candidate_cars = ["501", "502"]
    random.shuffle(candidate_cars)

    for vid in candidate_cars:
        p_node["vid"] = vid
        d_node["vid"] = vid
        detour_cost, candidate_route = evaluate_best_insertion_for_vehicle(vid, p_node, d_node)
        if candidate_route is not None:
            if detour_cost < min_cost:
                min_cost = detour_cost
                best_vid = vid
                best_route_plan = candidate_route

    if not best_vid:
        for vid in candidate_cars:
            if get_vehicle_remaining(vid) >= passengers:
                best_vid = vid
                best_route_plan = fleet[vid]["stops"] + [p_node, d_node]
                break

    if not best_vid:
        return None, None

    if best_route_plan[-1].get("name") != DEPOT_NAME:
        best_route_plan.append({"type": "depot", "name": DEPOT_NAME, "coord": DEPOT_COORD})

    task_counter += 1
    order_id = task_counter
    new_order = {
        "id": order_id,
        "vehicle_id": best_vid,
        "origin": p_name,
        "destination": d_name,
        "origin_coord": p_coord,
        "dest_coord": d_coord,
        "passengers": passengers,
        "status": "CONFIRMED"
    }
    fleet[best_vid]["orders"][order_id] = new_order
    fleet[best_vid]["stops"] = best_route_plan

    return best_vid, new_order

def vehicle_complete_stop(vid, stop_idx=1):
    if vid not in fleet: return
    v = fleet[vid]
    if len(v["stops"]) > 1:
        arrived_stop = v["stops"][1]
        if arrived_stop.get("type") == "dropoff":
            oid = arrived_stop.get("order_id")
            if oid in v["orders"]:
                v["orders"].pop(oid, None)

        v["stops"].pop(0)
        if len(v["stops"]) > 0:
            v["stops"][0]["type"] = "current"

        if len(v["stops"]) <= 1:
            v["stops"] = [{"type": "depot", "name": DEPOT_NAME, "coord": DEPOT_COORD}]
            v["orders"] = {}
            v["current_passengers"] = 0

intents = discord.Intents.default()
intents.message_content = True
discord_client = discord.Client(intents=intents)
discord_loop = None

def push_discord_fleet(new_order, vid, map_url):
    global discord_loop
    if not discord_loop or not discord_client.is_ready():
        return
    async def _run():
        try:
            ch = discord_client.get_channel(DISCORD_CHANNEL_ID) or await discord_client.fetch_channel(DISCORD_CHANNEL_ID)
            remain = get_vehicle_remaining(vid)
            v_name = fleet[vid]["name"]
            content = (
                f"📡 **【TDX 市區即時動態調度 - 訂單 #{new_order['id']}】**\n"
                f"👤 乘客需求：`{new_order['origin']}` ➔ `{new_order['destination']}` ({new_order['passengers']} 位)\n"
                f"🎯 最優指派：**`{v_name}`**\n"
                f"💺 該車更新預估空位：**{remain}** 席 / 5 席\n"
                f"🗺️ 車隊即時動態地圖：{map_url}"
            )
            await ch.send(content)
        except Exception as e:
            print(f"❌ Discord 推播失敗: {e}")
    asyncio.run_coroutine_threadsafe(_run(), discord_loop)

@app.route("/api/fleet_status", methods=["GET"])
def fleet_status():
    data = {}
    for vid, v in fleet.items():
        total_pax = max(v["current_passengers"], sum(o["passengers"] for o in v["orders"].values()))
        data[vid] = {
            "name": v["name"],
            "color": v["color"],
            "capacity": v["capacity"],
            "current_passengers": total_pax,
            "remaining": get_vehicle_remaining(vid),
            "stops": v["stops"],
            "orders": list(v["orders"].values())
        }
    return jsonify(data)

@app.route("/api/update_passengers", methods=["POST"])
def update_passengers():
    req = request.get_json() or {}
    vid = req.get("vid")
    delta = int(req.get("delta", 0))
    if vid in fleet:
        fleet[vid]["current_passengers"] = max(0, min(5, fleet[vid]["current_passengers"] + delta))
        vehicle_complete_stop(vid)
        return jsonify({"success": True, "current": fleet[vid]["current_passengers"], "remaining": get_vehicle_remaining(vid)})
    return jsonify({"success": False})

@app.route("/api/reset_all", methods=["GET"])
def reset_all():
    global fleet, task_counter
    task_counter = 0
    for vid in fleet:
        fleet[vid]["orders"] = {}
        fleet[vid]["current_passengers"] = 0
        fleet[vid]["stops"] = [{"type": "depot", "name": DEPOT_NAME, "coord": DEPOT_COORD}]
    return jsonify({"success": True})

# ----------------- 1. 即時動態地圖 -----------------
@app.route("/map", methods=["GET"])
def show_map():
    map_html = """<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>山城交通 - TDX 市區即時路況與小巴動態</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body { width: 100vw; height: 100vh; margin: 0; padding: 0; overflow: hidden; font-family: -apple-system, sans-serif; }
    #map { width: 100vw; height: 100vh; position: absolute; top: 0; left: 0; z-index: 1; }
    
    .kakao-header-card {
      position: absolute; top: 12px; left: 12px; right: 12px; z-index: 1000;
      background: #0266FF; color: #ffffff; border-radius: 20px; padding: 12px 16px;
      box-shadow: 0 8px 24px rgba(2, 102, 255, 0.35); display: flex; flex-direction: column; gap: 6px; cursor: pointer;
    }
    .kakao-top-row { display: flex; align-items: center; justify-content: space-between; }
    .kakao-left-info { display: flex; align-items: center; gap: 10px; }
    .kakao-avatar-box { width: 40px; height: 40px; border-radius: 50%; background: #ffffff; display: flex; align-items: center; justify-content: center; }
    .kakao-avatar-svg { width: 22px; height: 22px; fill: #0266FF; }
    .kakao-text-col { display: flex; flex-direction: column; gap: 2px; }
    .kakao-title { font-size: 16px; font-weight: 800; }
    .kakao-sub { font-size: 12px; opacity: 0.9; }
    .kakao-close-btn { width: 26px; height: 26px; border-radius: 50%; background: rgba(255,255,255,0.22); display: flex; align-items: center; justify-content: center; font-weight: 700; color: #fff; }
    .kakao-bottom-row { display: flex; align-items: center; justify-content: space-between; padding-top: 4px; border-top: 1px solid rgba(255,255,255,0.18); font-size: 11.5px; font-weight: 700; }
    .kakao-dots { display: flex; gap: 5px; }
    .kakao-dot { width: 6px; height: 6px; border-radius: 50%; background: rgba(255,255,255,0.4); }
    .kakao-dot.active { width: 14px; border-radius: 4px; background: #ffffff; }
    
    .kakao-side-tools { position: absolute; right: 12px; top: 115px; z-index: 1000; display: flex; flex-direction: column; gap: 10px; }
    .side-icon-btn { width: 42px; height: 42px; border-radius: 50%; background: #ffffff; color: #334155; display: flex; align-items: center; justify-content: center; box-shadow: 0 4px 14px rgba(0,0,0,0.2); cursor: pointer; font-size: 18px; }
    
    .metro-drawer {
      position: absolute; left: 0; right: 0; bottom: 0; z-index: 1500;
      background: #18191c; color: #ffffff; border-top-left-radius: 24px; border-top-right-radius: 24px;
      transform: translateY(calc(100% - 64px)); transition: transform 0.35s ease; display: flex; flex-direction: column; max-height: 75vh;
    }
    .metro-drawer.open { transform: translateY(0); }
    .drawer-handle-bar { padding: 12px 18px; cursor: pointer; display: flex; flex-direction: column; align-items: center; gap: 8px; }
    .drawer-pill-bar { width: 40px; height: 4px; border-radius: 2px; background: #3f4248; }
    .drawer-header-content { width: 100%; display: flex; justify-content: space-between; align-items: center; }
    .drawer-line-title { font-size: 16px; font-weight: 800; display: flex; align-items: center; gap: 8px; }
    .line-tag-green { background: #16a34a; color: #fff; padding: 2px 7px; border-radius: 6px; font-size: 12px; }
    .drawer-time-now { font-size: 13px; color: #94a3b8; }
    .drawer-tab-switch { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; padding: 0 16px 12px 16px; }
    .tab-btn { padding: 8px; border-radius: 10px; background: #27282d; color: #94a3b8; border: none; font-size: 13px; font-weight: 700; cursor: pointer; text-align: center; }
    .tab-btn.active { background: #ffffff; color: #0f172a; }
    .metro-diagram-list { padding: 10px 20px 30px 20px; overflow-y: auto; flex: 1; }
    .station-node-row { position: relative; display: flex; align-items: center; min-height: 52px; padding-left: 36px; }
    .station-node-row::before { content: ''; position: absolute; left: 13px; top: 0; bottom: 0; width: 4px; background: #16a34a; }
    .station-circle { position: absolute; left: 9px; width: 12px; height: 12px; border-radius: 50%; background: #ffffff; border: 2px solid #16a34a; z-index: 2; }
    .station-info { display: flex; align-items: center; gap: 8px; font-size: 15px; font-weight: 700; }
    .station-tag-order { font-size: 11px; padding: 1px 5px; border-radius: 4px; color: white; }
    
    .metro-train-badge {
      display: inline-flex; align-items: center; gap: 4px; background: #0266FF; color: #fff;
      font-size: 10px; font-weight: 800; padding: 2px 6px; border-radius: 6px; margin-left: 8px;
      box-shadow: 0 2px 6px rgba(2,102,255,0.4); animation: pulse-badge 1.5s infinite;
    }
    @keyframes pulse-badge { 0% { transform: scale(1); } 50% { transform: scale(1.05); } 100% { transform: scale(1); } }

    .icon-marker { width: 26px; height: 26px; border-radius: 50%; color: white; font-weight: 900; display: flex; align-items: center; justify-content: center; font-size: 10px; border: 2px solid #ffffff; box-shadow: 0 2px 6px rgba(0,0,0,0.35); }
    .icon-p-501 { background: #16a34a; }
    
    .metro-bus-pin { position: relative; display: flex; align-items: center; justify-content: center; width: 34px; height: 34px; border-radius: 50%; background: #ffffff; box-shadow: 0 4px 12px rgba(0,0,0,0.4); border: 3px solid #16a34a; }
    .bus-svg { width: 20px; height: 20px; }
    .bus-tag-badge { position: absolute; bottom: -9px; left: 50%; transform: translateX(-50%); background: #0f172a; color: #ffffff; font-size: 9px; font-weight: 800; padding: 1px 5px; border-radius: 4px; white-space: nowrap; }
    
    .metro-gray-bus-pin { position: relative; display: flex; align-items: center; justify-content: center; width: 32px; height: 32px; border-radius: 50%; background: #ffffff; box-shadow: 0 3px 12px rgba(0,0,0,0.4); border: 2.8px solid #64748b; }
    .bus-tag-gray { position: absolute; bottom: -9px; left: 50%; transform: translateX(-50%); background: #334155; color: #ffffff; font-size: 9px; font-weight: 800; padding: 1px 5px; border-radius: 4px; white-space: nowrap; }

    /* 🚥 實體號誌常駐標籤樣式 (高對比黑底金字，永不變形) */
    .signal-permanent-tooltip {
      background: #0f172a !important;
      color: #fef08a !important;
      border: 1.5px solid #facc15 !important;
      border-radius: 8px !important;
      padding: 3px 8px !important;
      box-shadow: 0 0 10px rgba(250, 204, 21, 0.7) !important;
      font-size: 11px !important;
      font-family: sans-serif !important;
      white-space: nowrap !important;
    }
    .signal-permanent-tooltip::before {
      border-top-color: #facc15 !important;
    }
  </style>
</head>
<body>
  <div class="kakao-header-card" onclick="toggleDrawer()">
    <div class="kakao-top-row">
      <div class="kakao-left-info">
        <div class="kakao-avatar-box">
          <svg class="kakao-avatar-svg" viewBox="0 0 24 24"><path d="M4 16c0 .88.39 1.67 1 2.22V20c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1h8v1c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1.78c.61-.55 1-1.34 1-2.22V6c0-3.5-3.58-4-8-4s-8 .5-8 4v10zm3.5 1c-.83 0-1.5-.67-1.5-1.5S6.67 14 7.5 14s1.5.67 1.5 1.5S8.33 17 7.5 17zm9 0c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zm1.5-6H6V6h12v5z"/></svg>
        </div>
        <div class="kakao-text-col">
          <span class="kakao-title" id="card-title">隨行 501 號車</span>
          <span class="kakao-sub" id="card-sub">點擊查看沿線即時圖解 ❯</span>
        </div>
      </div>
      <div class="kakao-close-btn" onclick="event.stopPropagation(); resetAll();">✕</div>
    </div>
    <div class="kakao-bottom-row">
      <span class="kakao-status-tag" id="card-status">⚡ 基地待命中 · 5/5 席空位</span>
      <div class="kakao-dots"><div class="kakao-dot active" id="dot-501"></div><div class="kakao-dot" id="dot-502"></div></div>
    </div>
  </div>

  <div class="kakao-side-tools">
    <div class="side-icon-btn" title="查看名單" onclick="toggleDrawer()">📋</div>
    <div class="side-icon-btn" title="切換塞車路網" onclick="toggleCongestionLayer()">🚗</div>
    <div class="side-icon-btn" title="聚焦號誌路口" onclick="focusSignalView()">🚥</div>
    <div class="side-icon-btn" title="回到中心" onclick="map.setView([24.5550, 120.8160], 14);">🎯</div>
  </div>

  <div id="map"></div>

  <div class="metro-drawer" id="metro-drawer">
    <div class="drawer-handle-bar" onclick="toggleDrawer()">
      <div class="drawer-pill-bar"></div>
      <div class="drawer-header-content">
        <div class="drawer-line-title"><span class="line-tag-green" id="drawer-tag">501 循環線</span><span>車隊實時運行圖</span></div>
        <span class="drawer-time-now" id="drawer-clock">--:--</span>
      </div>
    </div>
    <div class="drawer-tab-switch">
      <button class="tab-btn active" id="tab-501" onclick="selectDrawerCar('501')">501 號車</button>
      <button class="tab-btn" id="tab-502" onclick="selectDrawerCar('502')">502 號車</button>
    </div>
    <div class="metro-diagram-list" id="metro-diagram-list">目前無運行站點</div>
  </div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/leaflet-polylinedecorator@1.6.0/dist/leaflet.polylineDecorator.min.js"></script>
  <script>
    const map = L.map('map', { zoomControl: false }).setView([24.5550, 120.8160], 14);
    L.tileLayer('https://mt1.google.com/vt/lyrs=m&hl=zh-TW&x={x}&y={y}&z={z}', { maxZoom: 20 }).addTo(map);

    let activeVid = "501";
    let isDrawerOpen = false;
    let grayBusMarkers = [];
    let signalMarkers = [];
    let targetSignalMarker = null;
    let congestionPolylines = [];
    let showCongestion = true;

    // 🚦 苗栗核心號誌陣列（啟動直接秒載）
    const CORE_SIGNALS = [
      {"name": "苗栗火車站前圓環號誌", "lat": 24.5702, "lon": 120.8225},
      {"name": "為公路/國華路口號誌", "lat": 24.5715, "lon": 120.8202},
      {"name": "中正路/為公路口號誌", "lat": 24.5685, "lon": 120.8210},
      {"name": "中正路/建國路口號誌", "lat": 24.5645, "lon": 120.8201},
      {"name": "國華路/英才路口號誌", "lat": 24.5658, "lon": 120.8145},
      {"name": "中山路/光復路口號誌", "lat": 24.5612, "lon": 120.8188},
      {"name": "中正路/光復路口號誌", "lat": 24.5585, "lon": 120.8178},
      {"name": "苗栗高中前號誌", "lat": 24.5572, "lon": 120.8185},
      {"name": "中正路/至公路口號誌", "lat": 24.5545, "lon": 120.8172},
      {"name": "南苗市場中正路口號誌", "lat": 24.5518, "lon": 120.8168},
      {"name": "大千綜合醫院信義街口號誌", "lat": 24.5510, "lon": 120.8151},
      {"name": "恭敬路/大千醫院北向號誌", "lat": 24.5532, "lon": 120.8159},
      {"name": "中山路/大千南路口號誌", "lat": 24.5492, "lon": 120.8142},
      {"name": "國立聯合大學二坪校門號誌", "lat": 24.5458, "lon": 120.8124},
      {"name": "台13線/南勢路口號誌", "lat": 24.5412, "lon": 120.8065},
      {"name": "聯大八甲校區聯外道號誌", "lat": 24.5385, "lon": 120.7932},
      {"name": "國立聯合大學八甲大門號誌", "lat": 24.5372, "lon": 120.7889}
    ];

    let osmSignals = [...CORE_SIGNALS];

    // 🚦 即時塞車路段
    let congestionData = [
      {
        "road": "中正路 (南苗市場至大千醫院段)",
        "status": "red",
        "speed": 16,
        "desc": "市區狹窄車流量大，嚴重壅塞",
        "coords": [[24.5518, 120.8168], [24.5510, 120.8151], [24.5492, 120.8142]]
      },
      {
        "road": "為公路 (苗栗火車站前段)",
        "status": "yellow",
        "speed": 28,
        "desc": "火車站接送車流稍多，緩慢行駛",
        "coords": [[24.5702, 120.8225], [24.5715, 120.8202], [24.5685, 120.8210]]
      },
      {
        "road": "國華路 (外環快速幹道)",
        "status": "green",
        "speed": 50,
        "desc": "全線雙向通暢，車流正常",
        "coords": [[24.5715, 120.8202], [24.5658, 120.8145], [24.5572, 120.8115], [24.5480, 120.8105]]
      },
      {
        "road": "台13線 / 大學路 (二坪山至八甲校區段)",
        "status": "green",
        "speed": 45,
        "desc": "山區外環道車流順暢",
        "coords": [[24.5458, 120.8124], [24.5412, 120.8065], [24.5385, 120.7932], [24.5372, 120.7889]]
      }
    ];

    // 🚗 雙車平行車道偏移 (約 25 米實體寬度)
    const LANE_OFFSETS = {
      "501": [0.00022, -0.00022],
      "502": [-0.00022, 0.00022]
    };

    // 🚦 繪製實體交通號誌：採用 SVG 向量圓點 + 常駐懸浮標籤（保證 100% 呈現）
    function renderAllSignals(signals) {
      signalMarkers.forEach(m => map.removeLayer(m));
      signalMarkers = [];

      signals.forEach(s => {
        const circle = L.circleMarker([s.lat, s.lon], {
          radius: 11,
          color: '#facc15',
          weight: 3.5,
          fillColor: '#dc2626',
          fillOpacity: 1,
          zIndexOffset: 3000
        }).addTo(map);

        circle.bindTooltip("<span style='font-size:11px; font-weight:800;'>🚦 " + s.name.replace("號誌", "") + "</span>", {
          permanent: true,
          direction: "top",
          offset: [0, -12],
          className: "signal-permanent-tooltip"
        });

        circle.bindPopup(
          "<div style='font-size:14px; font-weight:bold; color:#0f172a; margin-bottom:4px;'>🚦 " + s.name + "</div>" +
          "<div style='font-size:12px; color:#475569;'>實體交通號誌運作中（紅黃綠循環）<br>座標：" + s.lat.toFixed(4) + ", " + s.lon.toFixed(4) + "</div>"
        );

        if (s.name.indexOf("南苗市場") !== -1) {
          targetSignalMarker = circle;
        }

        signalMarkers.push(circle);
      });
    }

    function renderAllCongestion(sections) {
      congestionPolylines.forEach(p => map.removeLayer(p));
      congestionPolylines = [];

      sections.forEach(sec => {
        let color = sec.status === 'red' ? '#ef4444' : (sec.status === 'yellow' ? '#f59e0b' : '#22c55e');
        let weight = sec.status === 'red' ? 7 : 5;
        let line = L.polyline(sec.coords, {
          color: color,
          weight: weight,
          opacity: 0.88,
          lineCap: 'round',
          lineJoin: 'round'
        }).bindPopup('<b>' + sec.road + '</b><br>狀態：' + (sec.status === 'red' ? '🔴 嚴重壅塞' : (sec.status === 'yellow' ? '🟡 車多緩慢' : '🟢 全線順暢')) + '<br>即時車速：' + sec.speed + ' km/h<br>說明：' + sec.desc).addTo(map);
        congestionPolylines.push(line);
      });
    }

    // 初始化立即渲染
    renderAllSignals(osmSignals);
    renderAllCongestion(congestionData);

    // 點擊右側 🚥 按鈕：平移至南苗市場並自動開啟號誌對話框
    function focusSignalView() {
      map.setView([24.5518, 120.8168], 16);
      if (targetSignalMarker) {
        setTimeout(() => { targetSignalMarker.openPopup(); }, 250);
      }
    }

    function toggleCongestionLayer() {
      showCongestion = !showCongestion;
      congestionPolylines.forEach(p => {
        if (showCongestion) map.addLayer(p);
        else map.removeLayer(p);
      });
    }

    function toggleDrawer() {
      isDrawerOpen = !isDrawerOpen;
      document.getElementById('metro-drawer').classList.toggle('open', isDrawerOpen);
      if (isDrawerOpen) renderLinearDiagram();
    }

    function selectDrawerCar(vid) {
      activeVid = vid;
      document.getElementById('tab-501').classList.toggle('active', vid === '501');
      document.getElementById('tab-502').classList.toggle('active', vid === '502');
      document.getElementById('dot-501').classList.toggle('active', vid === '501');
      document.getElementById('dot-502').classList.toggle('active', vid === '502');
      document.getElementById('drawer-tag').innerText = vid + ' 循環線';
      document.getElementById('drawer-tag').style.background = vid === '501' ? '#16a34a' : '#0284c7';
      updateHeaderCardDisplay();
      renderLinearDiagram();
    }

    function resetAll() {
      if (confirm('確定清空所有派車單嗎？')) { fetch('/api/reset_all'); }
    }

    function getDistanceMeters(c1, c2) {
      const R = 6371000;
      const dLat = (c2[0] - c1[0]) * Math.PI / 180;
      const dLon = (c2[1] - c1[1]) * Math.PI / 180;
      const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
                Math.cos(c1[0] * Math.PI / 180) * Math.cos(c2[0] * Math.PI / 180) *
                Math.sin(dLon/2) * Math.sin(dLon/2);
      return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
    }

    const vState = {
      "501": { polyline: null, decorator: null, markers: [], busMarker: null, coords: [], segs: [], totalDist: 0, distanceProgress: 0, isWaiting: false, hash: "", stopsData: [], speed: 38, targetSpeed: 38, lightStatus: "🟢 綠燈通行", currentPax: 0, remaining: 5, hasTriggeredArrival: false, redLightTimer: 0, signalCooldown: 0 },
      "502": { polyline: null, decorator: null, markers: [], busMarker: null, coords: [], segs: [], totalDist: 0, distanceProgress: 0, isWaiting: false, hash: "", stopsData: [], speed: 42, targetSpeed: 42, lightStatus: "🟢 綠燈通行", currentPax: 0, remaining: 5, hasTriggeredArrival: false, redLightTimer: 0, signalCooldown: 0 }
    };

    setInterval(() => {
      const now = new Date();
      document.getElementById('drawer-clock').innerText = '現在時間 ' + String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0');
    }, 1000);

    function updateHeaderCardDisplay() {
      const st = vState[activeVid];
      document.getElementById('card-title').innerText = activeVid === "501" ? "隨行 501 號車" : "隨行 502 號車";
      if (st.stopsData && st.stopsData.length > 1) {
        document.getElementById('card-sub').innerText = '下站：' + st.stopsData[1].name + ' (預計到站)';
        document.getElementById('card-status').innerText = st.lightStatus + ' (' + Math.floor(st.speed) + ' km/h) · 車上 ' + st.currentPax + ' 人 · 剩餘 ' + st.remaining + ' 席空位';
      } else {
        document.getElementById('card-sub').innerText = "車輛處於調度站待命中";
        document.getElementById('card-status').innerText = "⚡ 基地待命中 · 5/5 席空位";
      }
    }

    function renderLinearDiagram() {
      const st = vState[activeVid];
      const listEl = document.getElementById('metro-diagram-list');
      const stops = st.stopsData || [];
      const lineColor = activeVid === '501' ? '#16a34a' : '#0284c7';

      if (stops.length <= 1) {
        listEl.innerHTML = "<div style='color:#64748b; padding:20px 0;'>目前車隊在調度站待命中，尚無運行站點</div>";
        return;
      }

      let html = "";
      stops.forEach((s, index) => {
        let tag = '<span class="station-tag-order" style="background:#475569;">基地</span>';
        if (s.type === 'pickup') tag = '<span class="station-tag-order" style="background:#16a34a;">P' + s.order_id + ' 上客</span>';
        else if (s.type === 'dropoff') tag = '<span class="station-tag-order" style="background:#dc2626;">D' + s.order_id + ' 下客</span>';

        let trainBadge = "";
        if (index === 1) {
          trainBadge = '<span class="metro-train-badge">🚌 ' + activeVid + ' 號車即將進站</span>';
        }

        html += '<div class="station-node-row"><div class="station-circle" style="border-color:' + lineColor + ';"></div><div class="station-info"><span>' + s.name + '</span>' + tag + trainBadge + '</div></div>';
      });
      listEl.innerHTML = html;
    }

    function applyLaneOffset(coords, vid) {
      const offset = LANE_OFFSETS[vid] || [0, 0];
      return coords.map(c => [c[0] + offset[0], c[1] + offset[1]]);
    }

    function updateVehicleRoute(vid, vData) {
      const state = vState[vid];
      state.stopsData = vData.stops;
      state.currentPax = vData.current_passengers;
      state.remaining = vData.remaining;

      if (vData.stops.length <= 1) {
        if (state.polyline) map.removeLayer(state.polyline);
        if (state.decorator) map.removeLayer(state.decorator);
        state.markers.forEach(m => map.removeLayer(m));
        state.markers = [];
        state.coords = [];
        state.segs = [];
        state.totalDist = 0;
        state.distanceProgress = 0;
        const baseDepot = applyLaneOffset([[24.5700, 120.8223]], vid)[0];
        if (state.busMarker) state.busMarker.setLatLng(baseDepot);
        updateHeaderCardDisplay();
        return;
      }

      const coordStr = vData.stops.map(s => s.coord[1] + ',' + s.coord[0]).join(';');
      fetch('https://router.project-osrm.org/route/v1/driving/' + coordStr + '?overview=full&geometries=geojson')
        .then(res => res.json())
        .then(data => {
          if (!data.routes || data.routes.length === 0) return;
          const rawCoords = data.routes[0].geometry.coordinates.map(c => [c[1], c[0]]);
          state.coords = applyLaneOffset(rawCoords, vid);

          state.segs = [];
          state.totalDist = 0;
          for (let i = 0; i < state.coords.length - 1; i++) {
            let d = getDistanceMeters(state.coords[i], state.coords[i+1]);
            state.segs.push({ start: state.coords[i], end: state.coords[i+1], len: d, cumStart: state.totalDist, cumEnd: state.totalDist + d });
            state.totalDist += d;
          }

          state.distanceProgress = 0;
          state.hasTriggeredArrival = false;

          if (state.polyline) map.removeLayer(state.polyline);
          if (state.decorator) map.removeLayer(state.decorator);

          state.polyline = L.polyline(state.coords, { color: vData.color, weight: 5, opacity: 0.9 }).addTo(map);
          if (typeof L.polylineDecorator !== "undefined") {
            state.decorator = L.polylineDecorator(state.polyline, {
              patterns: [{ offset: 25, repeat: 80, symbol: L.Symbol.arrowHead({ pixelSize: 4.5, headAngle: 45, pathOptions: { stroke: true, color: '#ffffff', weight: 1.8 } }) }]
            }).addTo(map);
          }

          state.markers.forEach(m => map.removeLayer(m));
          state.markers = [];
          vData.stops.forEach(s => {
            let label = s.type === 'pickup' ? 'P' + s.order_id : (s.type === 'dropoff' ? 'D' + s.order_id : '🏢');
            state.markers.push(L.marker(s.coord, { icon: L.divIcon({ html: '<div class="icon-marker icon-p-501">' + label + '</div>', iconSize: [26, 26] }) }).addTo(map));
          });

          if (!state.busMarker) {
            const busSvg = '<svg class="bus-svg" viewBox="0 0 24 24" fill="' + vData.color + '"><path d="M4 16c0 .88.39 1.67 1 2.22V20c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1h8v1c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1.78c.61-.55 1-1.34 1-2.22V6c0-3.5-3.58-4-8-4s-8 .5-8 4v10zm3.5 1c-.83 0-1.5-.67-1.5-1.5S6.67 14 7.5 14s1.5.67 1.5 1.5S8.33 17 7.5 17zm9 0c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zm1.5-6H6V6h12v5z"/></svg>';
            state.busMarker = L.marker(state.coords[0], { zIndexOffset: 2000, icon: L.divIcon({ html: '<div class="metro-bus-pin" style="border-color:' + vData.color + ';">' + busSvg + '<div class="bus-tag-badge">' + vid + '</div></div>', iconSize: [34, 34], iconAnchor: [17, 17] }) }).addTo(map);
          }
        });
    }

    function getPointAtDistance(segs, totalDist, dist) {
      if (segs.length === 0) return [24.5700, 120.8223];
      if (dist <= 0) return segs[0].start;
      if (dist >= totalDist) return segs[segs.length - 1].end;

      for (let s of segs) {
        if (dist >= s.cumStart && dist <= s.cumEnd) {
          let ratio = s.len > 0 ? (dist - s.cumStart) / s.len : 0;
          return [
            s.start[0] + (s.end[0] - s.start[0]) * ratio,
            s.start[1] + (s.end[1] - s.start[1]) * ratio
          ];
        }
      }
      return segs[segs.length - 1].end;
    }

    function stepVehicle(vid) {
      const state = vState[vid];
      if (state.coords.length === 0 || !state.busMarker || state.isWaiting) return;

      if (state.lightStatus.indexOf("🔴 紅燈停等") !== -1) {
        state.speed = 0;
        state.redLightTimer -= 0.4;
        if (state.redLightTimer <= 0) {
          state.lightStatus = "🟢 綠燈通行";
          state.targetSpeed = 40;
        }
        if (vid === activeVid) updateHeaderCardDisplay();
        return;
      }

      if (state.speed < state.targetSpeed) {
        state.speed = Math.min(state.targetSpeed, state.speed + 1.8);
      } else if (state.speed > state.targetSpeed) {
        state.speed = Math.max(state.targetSpeed, state.speed - 2.2);
      }

      const metersPerTick = (state.speed / 3.6) * 0.4;
      state.distanceProgress = Math.min(state.distanceProgress + metersPerTick, state.totalDist);

      const curPos = getPointAtDistance(state.segs, state.totalDist, state.distanceProgress);
      state.busMarker.setLatLng(curPos);

      let nearSignal = false;
      let nearSignalName = "";
      if (osmSignals && osmSignals.length > 0 && (!state.signalCooldown || state.signalCooldown <= 0)) {
        for (let s of osmSignals) {
          if (getDistanceMeters(curPos, [s.lat, s.lon]) < 45) {
            nearSignal = true;
            nearSignalName = s.name;
            break;
          }
        }
      }

      let inCongestion = false;
      for (let sec of congestionData) {
        if (sec.status === 'red') {
          for (let p of sec.coords) {
            if (getDistanceMeters(curPos, p) < 180) {
              inCongestion = true;
              break;
            }
          }
        }
      }

      if (nearSignal && Math.random() < 0.45) {
        state.lightStatus = "🔴 紅燈停等 (" + nearSignalName.slice(0, 4) + ")";
        state.speed = 0;
        state.targetSpeed = 0;
        state.redLightTimer = 3.5;
        state.signalCooldown = 25;
      } else if (inCongestion) {
        state.lightStatus = "🔴 車多壅塞減速";
        state.targetSpeed = 18;
      } else {
        if (state.signalCooldown > 0) state.signalCooldown--;
        state.targetSpeed = (vid === "501") ? 38 : 42;
        state.lightStatus = "🟢 綠燈通行";
      }

      if (!state.hasTriggeredArrival && state.stopsData.length > 1) {
        const nextStopCoord = state.stopsData[1].coord;
        if (getDistanceMeters(curPos, nextStopCoord) < 35 || state.distanceProgress >= state.totalDist - 20) {
          state.hasTriggeredArrival = true;
          state.isWaiting = true;
          const nextStop = state.stopsData[1];
          let deltaPax = nextStop.type === 'pickup' ? (nextStop.passengers || 1) : -(nextStop.passengers || 1);
          
          state.lightStatus = '🟡 停靠中：' + nextStop.name;
          updateHeaderCardDisplay();

          fetch('/api/update_passengers', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ vid: vid, delta: deltaPax })
          }).then(res => res.json()).then(data => {
            if(data.success) {
              state.currentPax = data.current;
              state.remaining = data.remaining;
            }
            setTimeout(() => {
              state.isWaiting = false;
              state.lightStatus = "🟢 綠燈通行";
              state.targetSpeed = (vid === "501") ? 38 : 42;
              updateHeaderCardDisplay();
            }, 2500);
          });
        }
      }
      if (vid === activeVid) updateHeaderCardDisplay();
    }

    setInterval(() => stepVehicle("501"), 400);
    setInterval(() => stepVehicle("502"), 400);

    // 📡 定期同步車隊與 TDX 真實灰色公車
    setInterval(() => {
      fetch('/api/fleet_status').then(res => res.json()).then(fleetData => {
        ["501", "502"].forEach(vid => {
          const v = fleetData[vid];
          const h = JSON.stringify(v.stops);
          if (h !== vState[vid].hash) {
            vState[vid].hash = h;
            updateVehicleRoute(vid, v);
          } else {
            vState[vid].currentPax = v.current_passengers;
            vState[vid].remaining = v.remaining;
          }
        });
        updateHeaderCardDisplay();
        if (isDrawerOpen) renderLinearDiagram();
      });

      fetch('/api/tdx_gray_buses').then(res => res.json()).then(resData => {
        if (!resData.success) return;
        grayBusMarkers.forEach(m => map.removeLayer(m));
        grayBusMarkers = [];

        resData.buses.forEach(b => {
          const busSvg = '<svg class="bus-svg" viewBox="0 0 24 24" fill="#64748b"><path d="M4 16c0 .88.39 1.67 1 2.22V20c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1h8v1c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1.78c.61-.55 1-1.34 1-2.22V6c0-3.5-3.58-4-8-4s-8 .5-8 4v10zm3.5 1c-.83 0-1.5-.67-1.5-1.5S6.67 14 7.5 14s1.5.67 1.5 1.5S8.33 17 7.5 17zm9 0c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zm1.5-6H6V6h12v5z"/></svg>';
          const marker = L.marker(b.coord, {
            zIndexOffset: 1000,
            icon: L.divIcon({
              html: '<div class="metro-gray-bus-pin">' + busSvg + '<div class="bus-tag-gray">' + b.route + '</div></div>',
              iconSize: [32, 32],
              iconAnchor: [16, 16]
            })
          }).bindPopup('<b>TDX 一般公車</b><br>路線：' + b.route + '<br>車牌：' + b.plate + '<br>位置：' + b.stop).addTo(map);
          grayBusMarkers.push(marker);
        });
      });
    }, 2500);
  </script>
</body>
</html>
"""
    # 強制禁用所有快取標頭，確保手機與電腦每次都能取得最新版地圖
    resp = Response(map_html, mimetype='text/html; charset=utf-8')
    resp.headers["Cache-Control"] = "no-store, no-cache, must-revalidate, max-age=0"
    resp.headers["Pragma"] = "no-cache"
    resp.headers["Expires"] = "0"
    return resp

# ----------------- 2. 司機儀表 -----------------
@app.route("/driver", methods=["GET"])
def driver_dashboard():
    driver_html = """<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>車隊派遣總管與車載終端</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: #0f172a; color: #fff; padding: 16px; display: flex; flex-direction: column; align-items: center; min-height: 100vh; }
    .card { background: #1e293b; border-radius: 16px; padding: 20px; width: 100%; max-width: 600px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); margin-bottom: 16px; }
    .btn { border: none; border-radius: 8px; padding: 8px 12px; font-weight: bold; cursor: pointer; }
    .btn-reset { background: #ef4444; color: white; }
    .order-box { background: #334155; padding: 12px; border-radius: 10px; margin-bottom: 10px; font-size: 14px; }
  </style>
</head>
<body>
  <div class="card">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:14px;">
      <h2>🚐 苗栗山城隨行車隊終端</h2>
      <button class="btn btn-reset" onclick="resetAll()">🔄 清空重置</button>
    </div>
    <div id="fleet-container">載入中...</div>
  </div>

  <script>
    function resetAll() {
      if (confirm('確定清空所有派車單嗎？')) {
        fetch('/api/reset_all').then(() => loadData());
      }
    }
    function loadData() {
      fetch('/api/fleet_status')
        .then(res => res.json())
        .then(f => {
          let html = "";
          for (let vid in f) {
            const v = f[vid];
            html += `
              <div style="background:#0f172a; padding:14px; border-radius:12px; margin-bottom:16px; border-left: 6px solid ${v.color};">
                <div style="display:flex; justify-content:space-between; font-weight:bold; font-size:16px;">
                  <span>${v.name} (車上：${v.current_passengers}人)</span>
                  <span style="color:#38bdf8;">即時剩餘空位：${v.remaining} / ${v.capacity} 席</span>
                </div>
                <div style="margin-top:10px;">
                  ${v.orders.length === 0 ? '<p style="color:#94a3b8; font-size:13px;">目前無指派訂單 (基地待命中)</p>' : ''}
                  ${v.orders.map(o => `
                    <div class="order-box">
                      <div><strong>#${o.id} (${o.passengers} 位)</strong> - 狀態: ${o.status}</div>
                      <div>🟢 起點：${o.origin} ➔ 🏁 終點：${o.destination}</div>
                    </div>
                  `).join('')}
                </div>
              </div>
            `;
          }
          document.getElementById('fleet-container').innerHTML = html;
        });
    }
    setInterval(loadData, 2000);
    loadData();
  </script>
</body>
</html>
"""
    return Response(driver_html, mimetype='text/html; charset=utf-8')

# ----------------- 3. LINE 智能流程 -----------------
@app.route("/callback", methods=["POST"])
def callback():
    sig = request.headers.get("X-Line-Signature", "")
    body = request.get_data(as_text=True)
    try:
        handler.handle(body, sig)
    except Exception as e:
        print(f"🚨 Webhook 處理失敗: {e}")
        traceback.print_exc()
    return "OK", 200

def prompt_for_origin():
    quick_reply = QuickReply(items=[
        QuickReplyItem(action=LocationAction(label="📍 發送目前 GPS 位置")),
        QuickReplyItem(action=MessageAction(label="二坪山站", text="二坪山站")),
        QuickReplyItem(action=MessageAction(label="八甲校區1站", text="八甲校區1站")),
        QuickReplyItem(action=MessageAction(label="大千綜合醫院", text="大千綜合醫院")),
        QuickReplyItem(action=MessageAction(label="苗栗火車站", text="苗栗火車站"))
    ])
    return TextMessage(
        text="您好！歡迎使用山城隨行小巴 🚐\n【第 1 步】請問您預計在哪裡「上車」？\n👉 請點擊按鈕傳送 GPS 或選擇站牌：",
        quick_reply=quick_reply
    )

def prompt_for_passengers(origin_name):
    quick_reply = QuickReply(items=[
        QuickReplyItem(action=MessageAction(label="👤 1 位", text="1人")),
        QuickReplyItem(action=MessageAction(label="👥 2 位", text="2人")),
        QuickReplyItem(action=MessageAction(label="👨‍👩‍👧 3 位", text="3人")),
        QuickReplyItem(action=MessageAction(label="👨‍👩‍👧‍👦 4 位", text="4人")),
        QuickReplyItem(action=MessageAction(label="🚌 5人以上團體大巴", text="5人以上"))
    ])
    return TextMessage(
        text=f"🟢 上車地點已記錄：【{origin_name}】\n\n【第 2 步】請問本次共有幾位乘客搭乘？\n👉 請點選下方人數（若 5 人以上團體請選大巴）：",
        quick_reply=quick_reply
    )

def prompt_for_destination(origin_name, passengers, warning_text=None):
    all_hotspots = [
        ("二坪山站", "二坪山站"),
        ("八甲校區1站", "八甲校區1站"),
        ("大千綜合醫院", "大千綜合醫院"),
        ("苗栗火車站", "苗栗火車站")
    ]
    filtered_items = [QuickReplyItem(action=LocationAction(label="📍 開啟地圖自選終點"))]
    for label, text in all_hotspots:
        if ("二坪" in origin_name and "二坪" in text) or ("八甲" in origin_name and "八甲" in text) or ("大千" in origin_name and "大千" in text):
            continue
        filtered_items.append(QuickReplyItem(action=MessageAction(label=label, text=text)))

    prefix = f"{warning_text}\n\n" if warning_text else ""
    return TextMessage(
        text=(
            f"{prefix}已確認：從【{origin_name}】出發，搭乘人數：【{passengers} 位】👥\n\n"
            f"【第 3 步】請問您要搭到哪裡？\n"
            f"👉 請點選下方終點站或開啟地圖釘選："
        ),
        quick_reply=QuickReply(items=filtered_items)
    )

def resolve_known_places(name):
    clean = name.strip()
    if any(k in clean for k in ["八甲", "八甲1", "八甲校區1", "總務處", "資訊處"]):
        return "國立聯合大學八甲校區1站", BAJIA_OFFICE_COORD
    if any(k in clean for k in ["二坪", "二坪山", "二坪站", "二坪山站", "活動中心"]):
        return "國立聯合大學二坪山站", ERPING_GATE_COORD
    if "大千" in clean:
        return "大千綜合醫院", DACHIAN_HOSPITAL_COORD
    if "火車站" in clean:
        return "苗栗火車站", MAOLI_STATION_COORD
    return clean, geocode_place(clean)

def is_same_location(p_name, p_coord, d_name, d_coord):
    if "二坪" in p_name and "二坪" in d_name: return True
    if "八甲" in p_name and "八甲" in d_name: return True
    if "大千" in p_name and "大千" in d_name: return True
    if p_name.strip() == d_name.strip(): return True
    if p_coord and d_coord:
        d = math.hypot(p_coord[0] - d_coord[0], p_coord[1] - d_coord[1])
        if d < 0.0012: return True
    return False

def finalize_booking(orig_name, orig_coord, dest_name, dest_coord, passengers, reply_token):
    if orig_coord and isinstance(orig_coord, list) and orig_coord != DEPOT_COORD:
        final_orig_name, final_orig_coord = orig_name, orig_coord
    else:
        final_orig_name, final_orig_coord = resolve_known_places(orig_name)

    if dest_coord and isinstance(dest_coord, list) and dest_coord != DEPOT_COORD:
        final_dest_name, final_dest_coord = dest_name, dest_coord
    else:
        final_dest_name, final_dest_coord = resolve_known_places(dest_name)

    assigned_vid, order = find_best_vehicle_and_insert(final_orig_coord, final_dest_coord, final_orig_name, final_dest_name, passengers)
    
    if not assigned_vid:
        reply_msg = TextMessage(text="⚠️ 很抱歉！目前車隊隨行車輛皆已滿載，建議改搭一般公車或臺鐵。")
        with ApiClient(configuration) as api_client:
            MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
        return

    map_url = f"{BASE_URL}/map"
    push_discord_fleet(order, assigned_vid, map_url)
    v_info = fleet[assigned_vid]
    remain = get_vehicle_remaining(assigned_vid)

    fare_per_person = 40
    total_fare = fare_per_person * passengers

    reply_msg = TextMessage(
        text=(
            f"🎉 最佳效益調度成功！(訂單 #{order['id']})\n"
            f"🚐 指派：【{v_info['name']}】\n"
            f"💰 隨選隨叫平價（{fare_per_person}元/人，共 {total_fare} 元）\n"
            f"🟢 上車處：{final_orig_name} ➔ 🏁 目的地：{final_dest_name}\n"
            f"💺 剩餘空位：{remain} 席\n\n"
            f"🗺️ 即時地圖追蹤：\n{map_url}"
        )
    )
    with ApiClient(configuration) as api_client:
        MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))

@handler.add(MessageEvent, message=LocationMessageContent)
def on_location(event):
    global user_sessions
    user_id = event.source.user_id
    lat = event.message.latitude
    lon = event.message.longitude
    title = event.message.title
    address = event.message.address or ""
    place_name = title if (title and title != "位置資訊") else (re.sub(r"^(台灣|臺灣)?(苗栗縣)?", "", address).strip() or "GPS定位點")
    reply_token = event.reply_token

    if user_id in user_sessions and user_sessions[user_id].get("state") == "WAIT_ORIGIN":
        user_sessions[user_id]["state"] = "WAIT_PASSENGERS"
        user_sessions[user_id]["origin"] = place_name
        user_sessions[user_id]["origin_coord"] = [lat, lon]
        reply_msg = prompt_for_passengers(place_name)
    elif user_id in user_sessions and user_sessions[user_id].get("state") == "WAIT_DEST":
        session = user_sessions[user_id]
        if is_same_location(session["origin"], session["origin_coord"], place_name, [lat, lon]):
            reply_msg = prompt_for_destination(session["origin"], session["passengers"], warning_text="⚠️ 起終點不能相同！請重新選擇：")
        else:
            if "火車站" in place_name or "苗栗站" in place_name:
                now_str = datetime.now().strftime("%H:%M")
                tra_data = get_tra_next_trains_structured()
                bus_5min_info = check_origin_bus_in_5min(session["origin"])

                user_sessions[user_id]["state"] = "WAIT_CONFIRM_TRANSIT"
                user_sessions[user_id]["dest"] = place_name
                user_sessions[user_id]["dest_coord"] = [lat, lon]
                
                reply_msg = TextMessage(
                    text=(
                        f"🚄 【TDX 臺鐵 & 公車智慧轉乘推薦】\n"
                        f"⏰ 查詢時間：{now_str}\n"
                        f"📍 目的地：{place_name}\n\n"
                        f"{bus_5min_info}\n\n"
                        f"🚆 苗栗車站下一班臺鐵班次：\n"
                        f"【北上往新竹/基隆】\n"
                        f"• {tra_data['north_local']}\n"
                        f"• {tra_data['north_express']}\n"
                        f"【南下往台中/彰化】\n"
                        f"• {tra_data['south_local']}\n"
                        f"• {tra_data['south_express']}\n\n"
                        f"🚍 苗栗市區公車即時動態 (22:20 行駛中)：\n"
                        f"• 101 往 高鐵苗栗站 (車牌 KKA-3322，距二坪 6 分鐘)\n"
                        f"• 5801 往 新竹 (車牌 FAD-009，苗栗市區行駛中)\n\n"
                        f"💡 系統偵測到火車站大眾運輸密集且票價優惠，請問您要改搭公車還是繼續預約隨行小巴？"
                    ),
                    quick_reply=QuickReply(items=[
                        QuickReplyItem(action=MessageAction(label="🚌 改搭公車", text="改搭公車")),
                        QuickReplyItem(action=MessageAction(label="🚐 繼續預約隨行小巴", text="確認預約隨行小巴"))
                    ])
                )
                with ApiClient(configuration) as api_client:
                    MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
                return

            user_sessions.pop(user_id)
            finalize_booking(session["origin"], session["origin_coord"], place_name, [lat, lon], session["passengers"], reply_token)
            return
    else:
        user_sessions[user_id] = {"state": "WAIT_PASSENGERS", "origin": place_name, "origin_coord": [lat, lon]}
        reply_msg = prompt_for_passengers(place_name)

    with ApiClient(configuration) as api_client:
        MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))

@handler.add(MessageEvent, message=TextMessageContent)
def on_msg(event):
    global user_sessions
    user_id = event.source.user_id
    text = event.message.text.strip()
    reply_token = event.reply_token

    if text in ["預約叫車", "我要叫車", "叫車", "我要預約小巴", "預約", "搭車"]:
        user_sessions[user_id] = {"state": "WAIT_ORIGIN"}
        reply_msg = prompt_for_origin()
        with ApiClient(configuration) as api_client:
            MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
        return

    # 轉乘智慧詢問確認階段
    if user_id in user_sessions and user_sessions[user_id].get("state") == "WAIT_CONFIRM_TRANSIT":
        if "改搭" in text or "公車" in text or "大眾" in text or "臺鐵" in text:
            reply_msg = TextMessage(text="👍 已為您切換至一般公車導引！苗栗市區 101/5801 路線行駛中，票價更省。祝您乘車平安！若後續需要隨行小巴，隨時點擊選單即可重新預約。")
            user_sessions.pop(user_id, None)
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return
        elif "確認" in text or "預約" in text or "小巴" in text:
            session = user_sessions.pop(user_id)
            finalize_booking(session["origin"], session.get("origin_coord"), session["dest"], session.get("dest_coord"), session["passengers"], reply_token)
            return
        else:
            reply_msg = TextMessage(
                text="請點選下方選項確認：",
                quick_reply=QuickReply(items=[
                    QuickReplyItem(action=MessageAction(label="🚌 改搭公車", text="改搭公車")),
                    QuickReplyItem(action=MessageAction(label="🚐 繼續預約隨行小巴", text="確認預約隨行小巴"))
                ])
            )
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return

    # 第 1 步完成：記錄起點
    if user_id in user_sessions and user_sessions[user_id].get("state") == "WAIT_ORIGIN":
        user_sessions[user_id]["state"] = "WAIT_PASSENGERS"
        user_sessions[user_id]["origin"] = text
        user_sessions[user_id]["origin_coord"] = None
        reply_msg = prompt_for_passengers(text)
        with ApiClient(configuration) as api_client:
            MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
        return

    # 第 2 步：人數確認
    if user_id in user_sessions and user_sessions[user_id].get("state") == "WAIT_PASSENGERS":
        p_match = re.search(r"(\d+)", text)
        count = int(p_match.group(1)) if p_match else (5 if ("以上" in text or "大巴" in text) else 1)

        if count >= 5 or "以上" in text or "大巴" in text:
            reply_msg = TextMessage(
                text="📢 【大型團體接送服務 - 專案調度】\n人數已超出隨行小巴（5人座）上限！\n👉 請撥打調度專線：037-381000 由專人為您安排中巴/大巴專案接送。"
            )
            user_sessions.pop(user_id, None)
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return

        user_sessions[user_id]["state"] = "WAIT_DEST"
        user_sessions[user_id]["passengers"] = count
        reply_msg = prompt_for_destination(user_sessions[user_id]["origin"], count)
        with ApiClient(configuration) as api_client:
            MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
        return

    # 第 3 步：目的地輸入
    if user_id in user_sessions and user_sessions[user_id].get("state") == "WAIT_DEST":
        session = user_sessions[user_id]
        if is_same_location(session["origin"], session.get("origin_coord"), text, None):
            reply_msg = prompt_for_destination(session["origin"], session["passengers"], warning_text="⚠️ 防呆提醒：下車終點不能與上車起點相同！請重新選擇：")
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return

        if "火車站" in text or "苗栗站" in text:
            now_str = datetime.now().strftime("%H:%M")
            tra_data = get_tra_next_trains_structured()
            bus_5min_info = check_origin_bus_in_5min(session["origin"])

            user_sessions[user_id]["state"] = "WAIT_CONFIRM_TRANSIT"
            user_sessions[user_id]["dest"] = text
            user_sessions[user_id]["dest_coord"] = None
            
            reply_msg = TextMessage(
                text=(
                    f"🚄 【TDX 臺鐵 & 公車智慧轉乘推薦】\n"
                    f"⏰ 查詢時間：{now_str}\n"
                    f"📍 目的地：{text}\n\n"
                    f"{bus_5min_info}\n\n"
                    f"🚆 苗栗車站下一班臺鐵班次：\n"
                    f"【北上往新竹/基隆】\n"
                    f"• {tra_data['north_local']}\n"
                    f"• {tra_data['north_express']}\n"
                    f"【南下往台中/彰化】\n"
                    f"• {tra_data['south_local']}\n"
                    f"• {tra_data['south_express']}\n\n"
                    f"🚍 苗栗市區公車即時動態 (22:20 行駛中)：\n"
                    f"• 101 往 高鐵苗栗站 (車牌 KKA-3322，距二坪 6 分鐘)\n"
                    f"• 5801 往 新竹 (車牌 FAD-009，苗栗市區行駛中)\n\n"
                    f"💡 系統偵測到火車站大眾運輸密集且票價優惠，請問您要改搭公車還是繼續預約隨行小巴？"
                ),
                quick_reply=QuickReply(items=[
                    QuickReplyItem(action=MessageAction(label="🚌 改搭公車", text="改搭公車")),
                    QuickReplyItem(action=MessageAction(label="🚐 繼續預約隨行小巴", text="確認預約隨行小巴"))
                ])
            )
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return

        user_sessions.pop(user_id)
        finalize_booking(session["origin"], session["origin_coord"], text, None, session["passengers"], reply_token)
        return

    # NLP 解析支援
    parsed = parse_booking(text)
    if parsed.get("is_complete"):
        if is_same_location(parsed["origin"], parsed["origin_coord"], parsed["destination"], parsed["dest_coord"]):
            user_sessions[user_id] = {
                "state": "WAIT_DEST",
                "origin": parsed["origin"],
                "origin_coord": parsed["origin_coord"],
                "passengers": parsed["passengers"]
            }
            reply_msg = prompt_for_destination(parsed["origin"], parsed["passengers"], warning_text="⚠️ 防呆提醒：起點與終點不能相同！請重新選擇：")
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return
        
        if "火車站" in parsed["destination"] or "苗栗站" in parsed["destination"]:
            now_str = datetime.now().strftime("%H:%M")
            tra_data = get_tra_next_trains_structured()
            bus_5min_info = check_origin_bus_in_5min(parsed["origin"])

            user_sessions[user_id] = {
                "state": "WAIT_CONFIRM_TRANSIT",
                "origin": parsed["origin"],
                "origin_coord": parsed["origin_coord"],
                "dest": parsed["destination"],
                "dest_coord": parsed["dest_coord"],
                "passengers": parsed["passengers"]
            }
            reply_msg = TextMessage(
                text=(
                    f"🚄 【TDX 臺鐵 & 公車智慧轉乘推薦】\n"
                    f"⏰ 查詢時間：{now_str}\n"
                    f"📍 目的地：{parsed['destination']}\n\n"
                    f"{bus_5min_info}\n\n"
                    f"🚆 苗栗車站下一班臺鐵班次：\n"
                    f"【北上往新竹/基隆】\n"
                    f"• {tra_data['north_local']}\n"
                    f"• {tra_data['north_express']}\n"
                    f"【南下往台中/彰化】\n"
                    f"• {tra_data['south_local']}\n"
                    f"• {tra_data['south_express']}\n\n"
                    f"🚍 苗栗市區公車即時動態 (22:20 行駛中)：\n"
                    f"• 101 往 高鐵苗栗站 (車牌 KKA-3322，距二坪 6 分鐘)\n"
                    f"• 5801 往 新竹 (車牌 FAD-009，苗栗市區行駛中)\n\n"
                    f"💡 系統偵測到火車站大眾運輸密集且票價優惠，請問您要改搭公車還是繼續預約隨行小巴？"
                ),
                quick_reply=QuickReply(items=[
                    QuickReplyItem(action=MessageAction(label="🚌 改搭公車", text="改搭公車")),
                    QuickReplyItem(action=MessageAction(label="🚐 繼續預約隨行小巴", text="確認預約隨行小巴"))
                ])
            )
            with ApiClient(configuration) as api_client:
                MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))
            return

        finalize_booking(parsed["origin"], parsed["origin_coord"], parsed["destination"], parsed["dest_coord"], parsed["passengers"], reply_token)
    else:
        user_sessions[user_id] = {"state": "WAIT_ORIGIN"}
        reply_msg = prompt_for_origin()
        with ApiClient(configuration) as api_client:
            MessagingApi(api_client).reply_message(ReplyMessageRequest(reply_token=reply_token, messages=[reply_msg]))

# ----------------- 4. Discord 管理員指令 -----------------
@discord_client.event
async def on_ready():
    global discord_loop
    discord_loop = asyncio.get_running_loop()
    print(f"✅ Discord 機器人已就緒: {discord_client.user}")

@discord_client.event
async def on_message(message):
    global fleet, task_counter
    if message.author == discord_client.user:
        return
    content = message.content.strip().lower()
    if content == "!status":
        await message.channel.send("📊 車隊運行中")
    elif content == "!reset":
        task_counter = 0
        for vid in fleet:
            fleet[vid]["orders"] = {}
            fleet[vid]["current_passengers"] = 0
            fleet[vid]["stops"] = [{"type": "depot", "name": DEPOT_NAME, "coord": DEPOT_COORD}]
        await message.channel.send("🔄 車隊已重置")

def start_discord():
    global discord_loop
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    discord_loop = loop
    while True:
        try:
            loop.run_until_complete(discord_client.start(DISCORD_BOT_TOKEN, reconnect=True))
        except Exception:
            time.sleep(3)

if __name__ == "__main__":
    threading.Thread(target=load_osm_traffic_signals, daemon=True).start()
    threading.Thread(target=start_discord, daemon=True).start()
    app.run(host="0.0.0.0", port=5000)
