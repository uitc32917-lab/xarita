const map = L.map("map", {
  center: [30, 20],
  zoom: 2.5,
  worldCopyJump: true,
});

const layers = {
  street: L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution: "&copy; OpenStreetMap",
    maxZoom: 19,
  }),
  satellite: L.tileLayer(
    "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",
    {
      attribution: "&copy; Esri",
      maxZoom: 18,
    }
  ),
  dark: L.tileLayer(
    "https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png",
    {
      attribution: "&copy; CartoDB",
      maxZoom: 19,
    }
  ),
};

let currentLayer = layers.street.addTo(map);
const markersGroup = L.layerGroup().addTo(map);

const searchForm = document.getElementById("searchForm");
const searchInput = document.getElementById("searchInput");
const layerSelect = document.getElementById("layerSelect");
const clearPinsBtn = document.getElementById("clearPinsBtn");
const chips = document.querySelectorAll(".chip");

const routePanel = document.getElementById("routePanel");
const closeRoute = document.getElementById("closeRoute");
const routeButtons = document.querySelectorAll(".route-btn");
const routeInfo = document.getElementById("routeInfo");

const statusInfo = document.getElementById("statusInfo");
const statusCoords = document.getElementById("statusCoords");
const statusZoom = document.getElementById("statusZoom");
const weatherPanel = document.getElementById("weatherPanel");

// Belgilar va yo'nalish ma'lumotlarini saqlash
let pins = [];
let routeLayer = null;

// Yo'nalish panelini ko'rsatish
function showRoutePanel() {
  if (pins.length === 2) {
    routePanel.style.display = "block";
    routeInfo.innerHTML = `
      <div style="margin-bottom: 8px;">
        <strong>Belgilangan nuqtalar:</strong><br>
        <small>Belgi 1: ${pins[0].lat.toFixed(4)}, ${pins[0].lng.toFixed(4)}</small><br>
        <small>Belgi 2: ${pins[1].lat.toFixed(4)}, ${pins[1].lng.toFixed(4)}</small>
      </div>
      <div>Yo'nalish turini tanlang...</div>
    `;
    routeButtons.forEach((b) => b.classList.remove("active"));
  } else {
    routePanel.style.display = "none";
    if (routeLayer) {
      map.removeLayer(routeLayer);
      routeLayer = null;
    }
  }
}

// Yo'nalishni hisoblash va chizish
function calculateRoute(mode) {
  if (pins.length !== 2) return;
  
  const start = pins[0];
  const end = pins[1];
  const wp = L.latLng(start.lat, start.lng);
  const ep = L.latLng(end.lat, end.lng);
  
  // Eski yo'nalishni olib tashlash
  if (routeLayer) {
    map.removeLayer(routeLayer);
  }
  
  // Piyoda yo'nalish - ko'k chiziq
  if (mode === "foot") {
    const distance = wp.distanceTo(ep);
    const timeMinutes = Math.round(distance / 1.4 / 60); // 1.4 m/s = 5 km/h
    routeInfo.innerHTML = `
      <div style="margin-bottom: 8px;">
        <strong>🚶 Piyoda yo'nalish</strong>
      </div>
      <div>📄 Masofa: <strong>${(distance / 1000).toFixed(2)} km</strong></div>
      <div>⏱ Vaqt: <strong>~${timeMinutes} min</strong></div>
    `;
    routeLayer = L.polyline([wp, ep], { color: "#3b82f6", weight: 3 }).addTo(map);
    statusInfo.textContent = "🚶 Piyoda yo'nalish chizildi";
  }
  // Mashina yo'nalish - qizil chiziq
  else if (mode === "car") {
    const distance = wp.distanceTo(ep);
    const timeMinutes = Math.round(distance / 15 / 60); // 15 m/s = 54 km/h
    routeInfo.innerHTML = `
      <div style="margin-bottom: 8px;">
        <strong>🚗 Avtomobil yo'nalish</strong>
      </div>
      <div>📄 Masofa: <strong>${(distance / 1000).toFixed(2)} km</strong></div>
      <div>⏱ Vaqt: <strong>~${timeMinutes} min</strong></div>
    `;
    routeLayer = L.polyline([wp, ep], { color: "#ef4444", weight: 3 }).addTo(map);
    statusInfo.textContent = "🚗 Avtomobil yo'nalish chizildi";
  }
  // Samolyot yo'nalish - binafsha chizqli chiziq
  else if (mode === "flight") {
    const distance = wp.distanceTo(ep);
    const timeMinutes = Math.round(distance / 250 / 60); // 250 m/s = 900 km/h
    routeInfo.innerHTML = `
      <div style="margin-bottom: 8px;">
        <strong>✈️ Aviasafar yo'nalish</strong>
      </div>
      <div>📄 Masofa: <strong>${(distance / 1000).toFixed(2)} km</strong></div>
      <div>⏱ Vaqt: <strong>~${timeMinutes} min</strong></div>
    `;
    routeLayer = L.polyline([wp, ep], { color: "#8b5cf6", weight: 3, dashArray: "5, 5" }).addTo(map);
    statusInfo.textContent = "✈️ Aviasafar yo'nalish chizildi";
  }
}

// Ob-havo ma'lumotini olish
async function fetchWeather(lat, lng) {
  try {
    const res = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lng}&current=temperature_2m,relative_humidity_2m,weather_code,wind_speed_10m&timezone=auto`
    );
    const data = await res.json();
    return data.current;
  } catch (error) {
    console.error("Ob-havo ma'lumoti olinmadi:", error);
    return null;
  }
}

// Ob-havo emoji va tavsifi
function getWeatherEmoji(code) {
  if (code === 0) return "☀️ Ochiq";
  if (code === 1 || code === 2) return "🌤️ Qisman bulutli";
  if (code === 3) return "☁️ Bulutli";
  if (code === 45 || code === 48) return "🌫️ Tuman";
  if (code === 51 || code === 53 || code === 55) return "🌧️ Yomg'ir";
  if (code === 61 || code === 63 || code === 65) return "⛈️ Kuchli yomg'ir";
  if (code === 71 || code === 73 || code === 75) return "❄️ Qor";
  if (code === 77) return "❄️ Qor shamollari";
  if (code === 80 || code === 81 || code === 82) return "🌧️ Kuchli yomg'ir";
  if (code === 85 || code === 86) return "❄️ Qor yomg'iri";
  return "🌡️ Noma'lum";
}

// Ob-havo panelini ko'rsatish
function showWeatherPanel(lat, lng) {
  fetchWeather(lat, lng).then((weather) => {
    if (!weather) return;
    
    const temp = weather.temperature_2m;
    const humidity = weather.relative_humidity_2m;
    const windSpeed = weather.wind_speed_10m;
    const weatherInfo = getWeatherEmoji(weather.weather_code);
    
    weatherPanel.innerHTML = `
      <div class="weather-header">
        <span>Ob-havo</span>
        <button style="background: none; border: none; color: #cbd5e1; cursor: pointer; font-size: 14px;" onclick="document.getElementById('weatherPanel').style.display='none'">✕</button>
      </div>
      <div class="weather-content">
        <div class="weather-item"><strong>${weatherInfo}</strong></div>
        <div class="weather-item">🌡️ Harorat: <strong>${temp}°C</strong></div>
        <div class="weather-item">💧 Namlik: <strong>${humidity}%</strong></div>
        <div class="weather-item">🌬️ Shamol: <strong>${windSpeed} km/s</strong></div>
      </div>
    `;
    weatherPanel.style.display = "block";
  });
}

// Belgi qo'shish funksiyasi
function addPin(lat, lng, label) {
   const marker = L.marker([lat, lng]).addTo(markersGroup);
   marker.bindPopup(`<b>${label}</b><br>${lat.toFixed(4)}, ${lng.toFixed(4)}`).openPopup();
   
   pins.push({ lat, lng, label, marker });
   
   // Ob-havo ma'lumotini ko'rsatish
   showWeatherPanel(lat, lng);
   
   if (pins.length === 2) {
     showRoutePanel();
     statusInfo.textContent = "✅ 2 ta belgi qo'yildi. Yo'nalish turini tanlang";
   } else if (pins.length > 2) {
     const oldPin = pins.shift();
     markersGroup.removeLayer(oldPin.marker);
     showRoutePanel();
     statusInfo.textContent = "⚠️ 2 ta belgi ta'qida saqlandi";
   }
}

layerSelect.addEventListener("change", () => {
  map.removeLayer(currentLayer);
  currentLayer = layers[layerSelect.value].addTo(map);
});

clearPinsBtn.addEventListener("click", () => {
   markersGroup.clearLayers();
   pins = [];
   weatherPanel.style.display = "none";
   routePanel.style.display = "none";
   statusInfo.textContent = "Barcha belgilar tozalandi";
});

chips.forEach((chip) => {
  chip.addEventListener("click", () => {
    const lat = Number(chip.dataset.lat);
    const lng = Number(chip.dataset.lng);
    const name = chip.dataset.name;
    map.flyTo([lat, lng], 11, { duration: 1.4 });
    addPin(lat, lng, name);
    statusInfo.textContent = `${name} ga o'tildi`;
  });
});

searchForm.addEventListener("submit", async (e) => {
  e.preventDefault();
  const query = searchInput.value.trim();
  if (!query) return;

  statusInfo.textContent = `"${query}" qidirilmoqda...`;
  try {
    const res = await fetch(
      `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(query)}&limit=1`
    );
    const data = await res.json();
    if (!data.length) {
      statusInfo.textContent = `"${query}" topilmadi`;
      return;
    }
    const place = data[0];
    const lat = Number(place.lat);
    const lng = Number(place.lon);
    map.flyTo([lat, lng], 10, { duration: 1.5 });
    addPin(lat, lng, place.display_name.split(",")[0]);
    statusInfo.textContent = `Topildi: ${place.display_name}`;
  } catch {
    statusInfo.textContent = "Qidirishda xatolik yuz berdi";
  }
});

map.on("click", (e) => {
  const { lat, lng } = e.latlng;
  addPin(lat, lng, "Tanlangan nuqta");
  statusInfo.textContent = "Yangi belgi qo'yildi";
});

map.on("mousemove", (e) => {
  statusCoords.textContent = `Kenglik: ${e.latlng.lat.toFixed(2)}, Uzunlik: ${e.latlng.lng.toFixed(2)}`;
});

map.on("zoomend", () => {
  statusZoom.textContent = `Zoom: ${map.getZoom()}`;
});
