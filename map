
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>山城交通 - 即時小巴動態追蹤</title>
    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
        body { display: flex; flex-direction: column; height: 100vh; background-color: #f4f6f8; }
        
        /* 頂部標題列 */
        header { background: #1e293b; color: white; padding: 12px 16px; font-size: 16px; font-weight: bold; display: flex; justify-content: space-between; align-items: center; }
        .live-tag { background: #10b981; color: white; font-size: 12px; padding: 2px 8px; border-radius: 12px; animation: pulse 1.5s infinite; }
        @keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.5; } 100% { opacity: 1; } }

        /* 地圖區域 */
        #map { flex: 1; width: 100%; z-index: 1; }

        /* 底部到站資訊卡片 */
        .info-panel { background: white; border-top-left-radius: 16px; border-top-right-radius: 16px; padding: 16px; box-shadow: 0 -4px 12px rgba(0,0,0,0.08); z-index: 2; max-height: 40vh; overflow-y: auto; }
        .route-title { font-size: 15px; font-weight: bold; color: #334155; margin-bottom: 12px; }
        
        .station-item { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid #f1f5f9; }
        .station-item:last-child { border-bottom: none; }
        .station-name { font-size: 14px; font-weight: 500; color: #1e293b; }
        
        /* 到站標籤樣式 */
        .badge { padding: 4px 10px; border-radius: 6px; font-size: 12px; font-weight: bold; }
        .badge-arriving { background: #fee2e2; color: #ef4444; border: 1px solid #fca5a5; }
        .badge-minutes { background: #e0f2fe; color: #0284c7; border: 1px solid #bae6fd; }
        .badge-passed { background: #f1f5f9; color: #94a3b8; }
    </style>
</head>
<body>
    <header>
        <span>苗栗山城隨行小巴 501 號車</span>
        <span class="live-tag">● 即時定位中</span>
    </header>

    <div id="map"></div>

    <div class="info-panel">
        <div class="route-title">往 苗栗市區（大千綜合醫院）路線動態</div>
        <div id="station-list">
            <!-- 站點資訊由 JS 動態生成 -->
        </div>
    </div>

    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script>
        // 苗栗站點座標 (南庄 -> 三灣 -> 頭份 -> 苗栗車站 -> 大千醫院)
        const stations = [
            { name: "南庄遊客中心", coords: [24.5986, 120.9995], min: 0 },
            { name: "三灣市區招呼站", coords: [24.6534, 120.9575], min: 6 },
            { name: "頭份大化下站", coords: [24.6885, 120.9125], min: 14 },
            { name: "苗栗火車站", coords: [24.5701, 120.8236], min: 22 },
            { name: "大千綜合醫院", coords: [24.5578, 120.8203], min: 28 }
        ];

        const routeCoords = stations.map(s => s.coords);

        // 初始化地圖
        const map = L.map('map').setView([24.62, 120.92], 11);

        // 🌟 換成 Esri 開放街道圖資：免 Key、不擋連線、無水印、細節完整
        L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}', {
            attribution: 'Tiles &copy; Esri',
            maxZoom: 18
        }).addTo(map);

        // 繪製行車路線藍線
        L.polyline(routeCoords, { color: '#0284c7', weight: 5, opacity: 0.8 }).addTo(map);

        // 標記站點
        stations.forEach((st) => {
            L.circleMarker(st.coords, {
                radius: 6,
                fillColor: "#ffffff",
                color: "#0284c7",
                weight: 3,
                opacity: 1,
                fillOpacity: 1
            }).addTo(map).bindPopup(`<b>${st.name}</b>`);
        });

        // 小巴圖標
        const busIcon = L.divIcon({
            html: '<div style="font-size: 26px; text-shadow: 0 2px 4px rgba(0,0,0,0.3);">🚐</div>',
            iconSize: [30, 30],
            iconAnchor: [15, 15],
            className: 'bus-marker'
        });

        const busMarker = L.marker(routeCoords[0], { icon: busIcon }).addTo(map);

        // 動態移動模擬
        let step = 0;
        const totalSteps = 400;

        function updateBusMovement() {
            step++;
            const t = (step % totalSteps) / totalSteps;
            const totalSegments = routeCoords.length - 1;
            const progress = t * totalSegments;
            const segIndex = Math.min(Math.floor(progress), totalSegments - 1);
            const segFraction = progress - segIndex;

            const p1 = routeCoords[segIndex];
            const p2 = routeCoords[segIndex + 1];

            const currentLat = p1[0] + (p2[0] - p1[0]) * segFraction;
            const currentLng = p1[1] + (p2[1] - p1[1]) * segFraction;

            busMarker.setLatLng([currentLat, currentLng]);
            renderStationPanel(progress);
        }

        function renderStationPanel(currentProgress) {
            const listContainer = document.getElementById("station-list");
            listContainer.innerHTML = "";

            stations.forEach((st, idx) => {
                const item = document.createElement("div");
                item.className = "station-item";

                let badgeHtml = "";
                const diff = idx - currentProgress;

                if (diff < -0.1) {
                    badgeHtml = `<span class="badge badge-passed">已離站</span>`;
                } else if (diff >= -0.1 && diff <= 0.3) {
                    badgeHtml = `<span class="badge badge-arriving">即將到達</span>`;
                } else {
                    const estMin = Math.max(1, Math.round(diff * 7));
                    badgeHtml = `<span class="badge badge-minutes">${estMin} 分鐘</span>`;
                }

                item.innerHTML = `
                    <span class="station-name">${st.name}</span>
                    ${badgeHtml}
                `;
                listContainer.appendChild(item);
            });
        }

        setInterval(updateBusMovement, 1000);
        renderStationPanel(0);
    </script>
</body>
</html>
