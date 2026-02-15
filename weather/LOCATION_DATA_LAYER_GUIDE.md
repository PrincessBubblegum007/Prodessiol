# Location & Data Layer 开发指南

## 📋 目录

1. [架构概览](#架构概览)
2. [文件职责](#文件职责)
3. [核心功能详解](#核心功能详解)
4. [扩展功能示例](#扩展功能示例)
5. [调试技巧](#调试技巧)

---

## 🏗️ 架构概览

```
┌────────────────────────────────────────────────────┐
│                  UI Layer (app/)                   │
│              处理用户交互和数据展示                 │
└──────────────────┬─────────────────────────────────┘
                   │ 使用 Hooks
┌──────────────────▼─────────────────────────────────┐
│             Logic Layer (weather/)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │ useLocation  │  │  useWeather  │  │openMeteo │ │
│  │    .js       │──│     .js      │──│   .js    │ │
│  └──────────────┘  └──────────────┘  └──────────┘ │
└──────────────────┬─────────────────────────────────┘
                   │ 调用外部服务
┌──────────────────▼─────────────────────────────────┐
│              External Services                     │
│  • GPS (expo-location)                            │
│  • Open-Meteo API                                 │
│  • Reverse Geocoding                              │
└────────────────────────────────────────────────────┘
```

---

## 📁 文件职责

### `openMeteo.js` - API数据层

**职责：**

- ✅ 构建API请求URL
- ✅ 发送HTTP请求获取天气数据
- ✅ 单位转换（°C ↔ °F）
- ✅ 时间格式化
- ✅ 天气代码转文字描述
- ✅ 提供备用坐标

**输入输出：**

```javascript
// 输入
{ latitude: 39.9042, longitude: 116.4074 }

// 输出
{
  current: { temperature_2m: 15.5, ... },
  hourly: { time: [...], temperature_2m: [...], ... },
  daily: { time: [...], temperature_2m_max: [...], ... }
}
```

---

### `useLocation.js` - GPS定位层

**职责：**

- ✅ 请求位置权限
- ✅ 获取GPS坐标
- ✅ 反向地理编码（坐标→城市名）
- ✅ 错误处理和备用方案
- ✅ 提供重新检测功能

**返回值：**

```javascript
{
  coords: { latitude: 39.9042, longitude: 116.4074 },
  placeName: "Beijing, China",
  locationError: null,
  redetect: Function
}
```

---

### `useWeather.js` - 天气数据管理层

**职责：**

- ✅ 监听坐标变化
- ✅ 自动获取天气数据
- ✅ 管理加载状态
- ✅ 提供刷新功能
- ✅ 错误处理

**返回值：**

```javascript
{
  data: WeatherData | null,
  error: string | null,
  refreshing: boolean,
  refresh: Function,
  reload: Function
}
```

---

## 🔍 核心功能详解

### 1️⃣ GPS定位流程

```javascript
// useLocation.js 中的 detect 函数
const detect = async () => {
  try {
    // Step 1: 请求权限
    const { status } = await Location.requestForegroundPermissionsAsync();
    if (status !== "granted") {
      throw new Error("Location permission not granted.");
    }

    // Step 2: 获取当前位置
    const pos = await Location.getCurrentPositionAsync({
      accuracy: Location.Accuracy.Balanced,
    });

    // Step 3: 提取坐标
    const { latitude, longitude } = pos.coords;
    setCoords({ latitude, longitude });

    // Step 4: 反向地理编码
    const name = await reverseGeocodeName(latitude, longitude);
    setPlaceName(name ?? "Your location");
  } catch (e) {
    // 失败：使用备用坐标
    setCoords({ latitude: FALLBACK.latitude, longitude: FALLBACK.longitude });
    setPlaceName(FALLBACK.name);
    setError(`GPS not available. Using fallback.`);
  }
};
```

**权限状态说明：**

- `granted`: 用户已授权
- `denied`: 用户拒绝授权
- `undetermined`: 用户尚未决定

---

### 2️⃣ 反向地理编码实现

```javascript
async function reverseGeocodeName(latitude, longitude) {
  try {
    // 调用expo-location的反向地理编码API
    const res = await Location.reverseGeocodeAsync({ latitude, longitude });

    // API返回示例:
    // [{
    //   city: "Beijing",
    //   region: "Beijing",
    //   country: "China",
    //   postalCode: "100000",
    //   isoCountryCode: "CN",
    //   ...
    // }]

    const first = res?.[0];
    if (!first) return null;

    // 优先级顺序：城市 > 次区域 > 区域 > 地区
    const city =
      first.city || first.subregion || first.region || first.district || null;
    const country = first.country || null;

    // 格式化输出
    if (city && country) return `${city}, ${country}`;
    return city || country || null;
  } catch {
    return null;
  }
}
```

**为什么需要优先级？**

- 不同地区的地址结构不同
- 有些地方可能没有 `city` 字段
- 例如：乡村地区可能只有 `district` 或 `subregion`

---

### 3️⃣ API请求构建

```javascript
export function buildOpenMeteoUrl({ latitude, longitude }) {
  return (
    "https://api.open-meteo.com/v1/forecast" +
    `?latitude=${latitude}&longitude=${longitude}` +
    // 当前天气参数
    "&current=temperature_2m,apparent_temperature,wind_speed_10m,relative_humidity_2m,weather_code" +
    // 逐小时预报参数（未来48小时）
    "&hourly=temperature_2m,precipitation_probability,wind_speed_10m" +
    // 每日预报参数（未来7天）
    "&daily=temperature_2m_max,temperature_2m_min,precipitation_sum,weather_code" +
    "&forecast_days=7" +
    "&timezone=auto"
  );
}
```

**参数说明：**

| 参数                        | 说明         | 单位 |
| --------------------------- | ------------ | ---- |
| `temperature_2m`            | 2米高度温度  | °C   |
| `apparent_temperature`      | 体感温度     | °C   |
| `wind_speed_10m`            | 10米高度风速 | km/h |
| `relative_humidity_2m`      | 相对湿度     | %    |
| `precipitation_probability` | 降水概率     | %    |
| `precipitation_sum`         | 降水量       | mm   |
| `weather_code`              | WMO天气代码  | 0-99 |

---

### 4️⃣ 单位转换实现

```javascript
// 摄氏度转华氏度
export function cToF(c) {
  // 公式: F = (C × 9/5) + 32
  return (c * 9) / 5 + 32;
}

// 使用示例
const tempC = 25; // 25°C
const tempF = cToF(tempC); // 77°F

// 在UI中应用
const displayTemp = unit === "c" ? tempC : cToF(tempC);
```

---

### 5️⃣ 天气代码映射

```javascript
export function weatherCodeText(code) {
  if (code == null) return "—";

  // WMO天气代码标准映射表
  const map = [
    [0, "Clear"], // 晴朗
    [1, "Mainly clear"], // 基本晴朗
    [2, "Partly cloudy"], // 部分多云
    [3, "Overcast"], // 阴天
    [45, "Fog"], // 雾
    [48, "Rime fog"], // 雾凇
    [51, "Light drizzle"], // 小雨
    [53, "Drizzle"], // 毛毛雨
    [55, "Dense drizzle"], // 大毛毛雨
    [61, "Slight rain"], // 小雨
    [63, "Rain"], // 中雨
    [65, "Heavy rain"], // 大雨
    [71, "Slight snow"], // 小雪
    [73, "Snow"], // 中雪
    [75, "Heavy snow"], // 大雪
    [80, "Rain showers"], // 阵雨
    [95, "Thunderstorm"], // 雷暴
    [96, "Thunderstorm + hail"], // 雷暴+冰雹
  ];

  const found = map.find(([k]) => k === code);
  return found ? found[1] : `Code ${code}`;
}
```

---

## 🚀 扩展功能示例

### 扩展1: 添加空气质量指数 (AQI)

在 `openMeteo.js` 中添加：

```javascript
// 构建AQI请求URL
export function buildAirQualityUrl({ latitude, longitude }) {
  return (
    "https://air-quality-api.open-meteo.com/v1/air-quality" +
    `?latitude=${latitude}&longitude=${longitude}` +
    "&current=pm10,pm2_5,us_aqi" +
    "&timezone=auto"
  );
}

// 获取空气质量数据
export async function fetchAirQuality(coords) {
  const url = buildAirQualityUrl(coords);
  const res = await fetch(url);
  if (!res.ok) throw new Error(`AQI API error: HTTP ${res.status}`);
  return await res.json();
}

// AQI等级描述
export function aqiLevel(aqi) {
  if (aqi <= 50) return { level: "Good", color: "#00e400" };
  if (aqi <= 100) return { level: "Moderate", color: "#ffff00" };
  if (aqi <= 150) return { level: "Unhealthy for Sensitive", color: "#ff7e00" };
  if (aqi <= 200) return { level: "Unhealthy", color: "#ff0000" };
  if (aqi <= 300) return { level: "Very Unhealthy", color: "#8f3f97" };
  return { level: "Hazardous", color: "#7e0023" };
}
```

创建新Hook `useAirQuality.js`:

```javascript
import { useEffect, useState } from "react";
import { fetchAirQuality } from "./openMeteo";

export function useAirQuality(coords) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!coords) return;

    fetchAirQuality(coords)
      .then(setData)
      .catch((e) => setError(String(e?.message ?? e)));
  }, [coords?.latitude, coords?.longitude]);

  return { data, error };
}
```

---

### 扩展2: 添加历史天气对比

在 `openMeteo.js` 中添加：

```javascript
// 获取历史天气（过去7天）
export function buildHistoricalUrl({ latitude, longitude }) {
  const today = new Date();
  const weekAgo = new Date(today.getTime() - 7 * 24 * 60 * 60 * 1000);

  const endDate = today.toISOString().split("T")[0];
  const startDate = weekAgo.toISOString().split("T")[0];

  return (
    "https://archive-api.open-meteo.com/v1/archive" +
    `?latitude=${latitude}&longitude=${longitude}` +
    `&start_date=${startDate}&end_date=${endDate}` +
    "&daily=temperature_2m_max,temperature_2m_min" +
    "&timezone=auto"
  );
}

export async function fetchHistorical(coords) {
  const url = buildHistoricalUrl(coords);
  const res = await fetch(url);
  if (!res.ok) throw new Error(`Historical API error: HTTP ${res.status}`);
  return await res.json();
}
```

---

### 扩展3: 添加多语言支持

创建 `weather/i18n.js`:

```javascript
const translations = {
  en: {
    clear: "Clear",
    rain: "Rain",
    snow: "Snow",
    loading: "Loading weather…",
    error: "Failed to load weather data",
  },
  zh: {
    clear: "晴朗",
    rain: "雨",
    snow: "雪",
    loading: "正在加载天气…",
    error: "无法加载天气数据",
  },
};

export function t(key, lang = "en") {
  return translations[lang]?.[key] ?? key;
}

// 增强的天气代码函数
export function weatherCodeText(code, lang = "en") {
  const mapEN = {
    0: "Clear",
    61: "Slight rain",
    71: "Slight snow",
    // ...
  };

  const mapZH = {
    0: "晴朗",
    61: "小雨",
    71: "小雪",
    // ...
  };

  const map = lang === "zh" ? mapZH : mapEN;
  return map[code] ?? `Code ${code}`;
}
```

---

### 扩展4: 添加缓存机制

创建 `weather/useWeatherCache.js`:

```javascript
import AsyncStorage from "@react-native-async-storage/async-storage";
import { useEffect, useState } from "react";
import { fetchWeather } from "./openMeteo";

const CACHE_KEY = "weather_cache";
const CACHE_DURATION = 10 * 60 * 1000; // 10分钟

export function useWeatherCache(coords) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (!coords) return;

    const load = async () => {
      try {
        // 1. 尝试从缓存读取
        const cacheKey = `${CACHE_KEY}_${coords.latitude}_${coords.longitude}`;
        const cached = await AsyncStorage.getItem(cacheKey);

        if (cached) {
          const { data: cachedData, timestamp } = JSON.parse(cached);
          const age = Date.now() - timestamp;

          // 如果缓存未过期，直接使用
          if (age < CACHE_DURATION) {
            setData(cachedData);
            setLoading(false);
            return;
          }
        }

        // 2. 缓存过期或不存在，从API获取
        const freshData = await fetchWeather(coords);

        // 3. 保存到缓存
        await AsyncStorage.setItem(
          cacheKey,
          JSON.stringify({
            data: freshData,
            timestamp: Date.now(),
          }),
        );

        setData(freshData);
      } catch (e) {
        setError(String(e?.message ?? e));
      } finally {
        setLoading(false);
      }
    };

    load();
  }, [coords?.latitude, coords?.longitude]);

  return { data, error, loading };
}
```

---

### 扩展5: 添加位置搜索功能

创建 `weather/useLocationSearch.js`:

```javascript
import * as Location from "expo-location";
import { useState } from "react";

export function useLocationSearch() {
  const [searching, setSearching] = useState(false);
  const [results, setResults] = useState([]);
  const [error, setError] = useState(null);

  const search = async (query) => {
    if (!query || query.length < 2) {
      setResults([]);
      return;
    }

    setSearching(true);
    setError(null);

    try {
      // 正向地理编码：城市名 → 坐标
      const locations = await Location.geocodeAsync(query);

      // 为每个结果反向地理编码获取完整地址
      const enriched = await Promise.all(
        locations.slice(0, 5).map(async (loc) => {
          const reverseResult = await Location.reverseGeocodeAsync({
            latitude: loc.latitude,
            longitude: loc.longitude,
          });

          const place = reverseResult?.[0];
          const name = place
            ? `${place.city || place.region}, ${place.country}`
            : "Unknown location";

          return {
            name,
            latitude: loc.latitude,
            longitude: loc.longitude,
          };
        }),
      );

      setResults(enriched);
    } catch (e) {
      setError(String(e?.message ?? e));
      setResults([]);
    } finally {
      setSearching(false);
    }
  };

  return { search, searching, results, error };
}
```

使用示例：

```javascript
import { useLocationSearch } from "../weather/useLocationSearch";

function LocationSearchBar() {
  const { search, searching, results } = useLocationSearch();

  return (
    <View>
      <TextInput placeholder="Search city..." onChangeText={search} />
      {searching && <ActivityIndicator />}
      {results.map((loc, i) => (
        <TouchableOpacity key={i} onPress={() => selectLocation(loc)}>
          <Text>{loc.name}</Text>
        </TouchableOpacity>
      ))}
    </View>
  );
}
```

---

## 🐛 调试技巧

### 1. 调试GPS定位

```javascript
// 在 useLocation.js 中添加详细日志
const detect = async () => {
  console.log("🔍 [Location] Starting detection...");

  try {
    const { status } = await Location.requestForegroundPermissionsAsync();
    console.log("🔐 [Location] Permission status:", status);

    const pos = await Location.getCurrentPositionAsync({
      accuracy: Location.Accuracy.Balanced,
    });
    console.log("📍 [Location] GPS coords:", pos.coords);

    const name = await reverseGeocodeName(
      pos.coords.latitude,
      pos.coords.longitude,
    );
    console.log("🏙️ [Location] Place name:", name);
  } catch (e) {
    console.error("❌ [Location] Error:", e);
  }
};
```

### 2. 调试API请求

```javascript
// 在 openMeteo.js 中添加
export async function fetchWeather(coords) {
  const url = buildOpenMeteoUrl(coords);
  console.log("🌐 [API] Request URL:", url);

  const res = await fetch(url);
  console.log("📡 [API] Response status:", res.status);

  const json = await res.json();
  console.log("📦 [API] Data keys:", Object.keys(json));

  return json;
}
```

### 3. 测试不同坐标

```javascript
// 测试用坐标
export const TEST_LOCATIONS = {
  beijing: { latitude: 39.9042, longitude: 116.4074, name: "Beijing" },
  london: { latitude: 51.5074, longitude: -0.1278, name: "London" },
  tokyo: { latitude: 35.6762, longitude: 139.6503, name: "Tokyo" },
  newYork: { latitude: 40.7128, longitude: -74.006, name: "New York" },
};

// 在开发时快速切换
const { coords, placeName } = useLocation();
// const coords = TEST_LOCATIONS.tokyo; // 测试用
```

---

## 📊 数据流示例

完整的数据流追踪：

```javascript
// 1. 用户打开应用
console.log("Step 1: App mounted");

// 2. useLocation 开始获取位置
console.log("Step 2: Requesting GPS...");
// → Permission: granted
// → Coords: { latitude: 39.9042, longitude: 116.4074 }
// → Place: "Beijing, China"

// 3. useWeather 检测到 coords 变化
console.log("Step 3: Coords changed, fetching weather...");
// → URL: https://api.open-meteo.com/v1/forecast?latitude=39.9042&longitude=116.4074...

// 4. API 返回数据
console.log("Step 4: Weather data received");
// → Current: { temperature_2m: 15.5, ... }
// → Hourly: { time: [...24 items], temperature_2m: [...] }
// → Daily: { time: [...7 items], temperature_2m_max: [...] }

// 5. UI 处理并显示
console.log("Step 5: UI rendering data");
// → Hourly chart: 24 data points
// → Daily chart: 7 data points
// → Current card: 15.5°C
```

---

## ✅ 最佳实践

### 1. 错误处理

```javascript
// ✅ 好的错误处理
try {
  const data = await fetchWeather(coords);
  setData(data);
} catch (e) {
  // 记录错误
  console.error("[Weather] Failed:", e);

  // 给用户友好的提示
  setError("Unable to load weather. Please try again.");

  // 可选：上报错误到监控服务
  // logErrorToService(e);
}

// ❌ 避免吞掉错误
try {
  const data = await fetchWeather(coords);
} catch {} // 空的catch，用户不知道发生了什么
```

### 2. 防止过度请求

```javascript
// ✅ 使用防抖
import { useCallback } from "react";
import { debounce } from "lodash";

const debouncedSearch = useCallback(
  debounce((query) => search(query), 500),
  [],
);
```

### 3. 清理副作用

```javascript
useEffect(() => {
  let cancelled = false;

  const load = async () => {
    const data = await fetchWeather(coords);
    if (!cancelled) {
      // 组件可能已卸载
      setData(data);
    }
  };

  load();

  return () => {
    cancelled = true; // 清理
  };
}, [coords]);
```

---

## 📚 相关资源

- [Expo Location API](https://docs.expo.dev/versions/latest/sdk/location/)
- [Open-Meteo API文档](https://open-meteo.com/en/docs)
- [WMO天气代码](https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM)
- [React Hooks最佳实践](https://react.dev/reference/react)

---

## 🎯 总结

作为 Location & Data Layer 的开发者，你的职责是：

1. **可靠性**: 确保GPS和API调用稳定
2. **性能**: 避免不必要的请求，使用缓存
3. **用户体验**: 提供清晰的错误提示和加载状态
4. **可维护性**: 保持代码清晰，便于其他人理解和扩展

记住：**这一层是整个应用的基础，UI层完全依赖你提供的数据！**
