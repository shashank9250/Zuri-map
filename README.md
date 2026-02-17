<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>The Zuri - Interactive Guest Map</title>
    
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
        body { margin: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        #map { height: 70vh; width: 100vw; background: #f4f4f4; }
        
        .ui-container {
            padding: 15px;
            background: #fff;
            height: 30vh;
            box-sizing: border-box;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
            overflow-y: auto;
        }

        .search-box {
            width: 100%;
            padding: 12px;
            margin-bottom: 10px;
            border: 1px solid #ccc;
            border-radius: 25px;
            font-size: 16px;
        }

        .btn-nav {
            background: #004a99;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
        }

        .location-label {
            background: rgba(255, 255, 255, 0.8);
            border: 1px solid #333;
            border-radius: 3px;
            padding: 2px 5px;
            font-size: 12px;
            white-space: nowrap;
        }
    </style>
</head>
<body>

<div id="map"></div>

<div class="ui-container">
    <input type="text" id="search" class="search-box" placeholder="Search for: Lobby, Pool, Casino, Wing..." onkeyup="filterLocations()">
    <div id="results"></div>
    <p id="nav-instruction" style="font-size: 14px; color: #666;">Tap a location to see where it is.</p>
    <button class="btn-nav" onclick="resetView()">Reset View</button>
</div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>
    // 1. Map Setup
    const map = L.map('map', {
        crs: L.CRS.Simple,
        minZoom: -1,
        maxZoom: 2
    });

    const bounds = [[0, 0], [1000, 750]]; // Aspect ratio of your map image
    const image = L.imageOverlay('map.png', bounds).addTo(map);
    map.fitBounds(bounds);

    // 2. Database of Locations (Approx coordinates based on your image)
    const locations = [
        { name: "Lobby", coords: [240, 615], desc: "Main Entrance & Reception" },
        { name: "Swimming Pool", coords: [515, 615], desc: "Main Pool & Waterfall area" },
        { name: "Casino Deltin", coords: [260, 410], desc: "Gaming & Entertainment" },
        { name: "Waterfalls Cafe", coords: [350, 615], desc: "Dining area" },
        { name: "Fins (Beach)", coords: [880, 500], desc: "Beachfront Dining" },
        { name: "Maya Spa", coords: [275, 410], desc: "Wellness & Spa" },
        { name: "Cricket Lawns", coords: [600, 450], desc: "Sports area" },
        { name: "East Wing (Rooms 61-182)", coords: [550, 100], desc: "Guest Rooms" },
        { name: "North Wing (Rooms 7-120)", coords: [550, 850], desc: "Guest Rooms" },
        { name: "South Wing (Rooms 31-150)", coords: [550, 400], desc: "Guest Rooms" }
    ];

    let markers = [];
    let polyline = null;

    // 3. Add markers to map
    locations.forEach(loc => {
        const marker = L.marker(loc.coords).bindPopup(`<b>${loc.name}</b><br>${loc.desc}`);
        markers.push({ name: loc.name.toLowerCase(), marker: marker, coords: loc.coords });
    });

    // 4. Navigation Logic
    function navigateTo(name) {
        const destination = locations.find(l => l.name === name);
        if (destination) {
            // Remove previous lines
            if (polyline) map.removeLayer(polyline);

            // Zoom to location
            map.flyTo(destination.coords, 1);
            destination.marker.addTo(map).openPopup();

            // Simulate "Shortest Path" from Lobby (since GPS doesn't work on flat images)
            const lobbyCoords = [240, 615];
            polyline = L.polyline([lobbyCoords, destination.coords], {color: 'blue', dashArray: '10, 10'}).addTo(map);
            
            document.getElementById('nav-instruction').innerText = `Path shown from Lobby to ${name}`;
        }
    }

    function filterLocations() {
        const query = document.getElementById('search').value.toLowerCase();
        const resultsDiv = document.getElementById('results');
        resultsDiv.innerHTML = '';

        if (query.length < 2) return;

        const filtered = locations.filter(l => l.name.toLowerCase().includes(query));
        filtered.forEach(l => {
            const div = document.createElement('div');
            div.style.padding = "8px";
            div.style.borderBottom = "1px solid #eee";
            div.style.cursor = "pointer";
            div.innerHTML = `<strong>${l.name}</strong>`;
            div.onclick = () => navigateTo(l.name);
            resultsDiv.appendChild(div);
        });
    }

    function resetView() {
        map.fitBounds(bounds);
        if (polyline) map.removeLayer(polyline);
        document.getElementById('search').value = '';
        document.getElementById('results').innerHTML = '';
    }
</script>
</body>
</html>
