# 🚀 Location & Data Layer 快速参考

## 📦 三个核心文件

| 文件             | 职责       | 主要函数                                        |
| ---------------- | ---------- | ----------------------------------------------- |
| `openMeteo.js`   | API & 工具 | `fetchWeather()`, `cToF()`, `weatherCodeText()` |
| `useLocation.js` | GPS定位    | `useLocation()` → `{coords, placeName}`         |
| `useWeather.js`  | 数据管理   | `useWeather(coords)` → `{data, refresh}`        |

---

## 🔄 数据流

```
useLocation() → coords → useWeather(coords) → data → UI
```

---

## 💡 常用代码片段

### 1. 获取位置和天气

```javascript
import { useLocation } from "./weather/useLocation";
import { useWeather } from "./weather/useWeather";

function MyComponent() {
  // 获取位置
  const { coords, placeName, locationError, redetect } = useLocation();

  // 获取天气
  const { data, error, refreshing, refresh } = useWeather(coords);

  if (error) return <Text>Error: {error}</Text>;
  if (!data) return <ActivityIndicator />;

  return (
    <Text>
      {placeName}: {data.current.temperature_2m}°C
    </Text>
  );
}
```

---

### 2. 温度单位转换

```javascript
import { cToF, chipLabel } from "./weather/openMeteo";

const tempC = 25;
const tempF = cToF(tempC); // 77

const displayTemp = unit === "c" ? tempC : tempF;
const label = chipLabel(unit); // "°C" 或 "°F"
```

---

### 3. 格式化时间

```javascript
import { formatHour, formatDay } from "./weather/openMeteo";

formatHour("2026-01-29T14:30"); // "14:30"
formatDay("2026-01-29"); // "29/01"
```

---

### 4. 天气代码转文字

```javascript
import { weatherCodeText } from "./weather/openMeteo";

weatherCodeText(0); // "Clear"
weatherCodeText(61); // "Slight rain"
weatherCodeText(95); // "Thunderstorm"
```

---

### 5. 处理小时数据

```javascript
const hourlyData = useMemo(() => {
  if (!data?.hourly?.time) return [];

  return data.hourly.time.slice(0, 24).map((time, i) => ({
    time,
    label: formatHour(time),
    temp:
      unit === "c"
        ? data.hourly.temperature_2m[i]
        : cToF(data.hourly.temperature_2m[i]),
    rain: data.hourly.precipitation_probability[i],
  }));
}, [data, unit]);
```

---

### 6. 处理每日数据

```javascript
const dailyData = useMemo(() => {
  if (!data?.daily?.time) return [];

  return data.daily.time.map((day, i) => ({
    day,
    label: formatDay(day),
    max:
      unit === "c"
        ? data.daily.temperature_2m_max[i]
        : cToF(data.daily.temperature_2m_max[i]),
    min:
      unit === "c"
        ? data.daily.temperature_2m_min[i]
        : cToF(data.daily.temperature_2m_min[i]),
    weather: weatherCodeText(data.daily.weather_code[i]),
  }));
}, [data, unit]);
```

---

### 7. 手动刷新数据

```javascript
<ScrollView
  refreshControl={
    <RefreshControl refreshing={refreshing} onRefresh={refresh} />
  }
>
  {/* 内容 */}
</ScrollView>
```

---

### 8. 重新检测位置

```javascript
<TouchableOpacity onPress={redetect}>
  <Text>🔄 Refresh Location</Text>
</TouchableOpacity>
```

---

## 🎯 API 数据结构

### fetchWeather() 返回值

```javascript
{
  current: {
    temperature_2m: 15.5,              // 当前温度 (°C)
    apparent_temperature: 13.2,         // 体感温度 (°C)
    wind_speed_10m: 12.5,              // 风速 (km/h)
    relative_humidity_2m: 65,          // 湿度 (%)
    weather_code: 0                     // 天气代码
  },

  hourly: {
    time: ["2026-01-29T00:00", ...],   // 时间数组 (168个)
    temperature_2m: [15.5, 15.2, ...], // 温度数组
    precipitation_probability: [10, ...], // 降水概率 (%)
    wind_speed_10m: [12.5, ...]        // 风速数组
  },

  daily: {
    time: ["2026-01-29", ...],         // 日期数组 (7天)
    temperature_2m_max: [18.5, ...],   // 最高温
    temperature_2m_min: [12.1, ...],   // 最低温
    precipitation_sum: [0.5, ...],     // 降水量 (mm)
    weather_code: [0, ...]             // 天气代码
  }
}
```

---

## 🔐 权限处理

### 检查和请求权限

```javascript
import * as Location from "expo-location";

// 请求前台定位权限
const { status } = await Location.requestForegroundPermissionsAsync();

// 状态值
// "granted" - 已授权
// "denied" - 拒绝
// "undetermined" - 未决定
```

---

## 🐛 常见问题

### Q: Web版无法获取GPS？

**A:** 浏览器可能阻止GPS访问，使用 Android/iOS 模拟器或真机测试。

### Q: API返回429错误？

**A:** 请求太频繁，Open-Meteo 有速率限制（10,000次/天）。

### Q: 坐标没变化但一直请求API？

**A:** 检查 `useEffect` 依赖项，确保只在坐标真正变化时触发。

### Q: 反向地理编码返回 null？

**A:** 某些地区可能没有详细地址信息，提供备用显示文本。

---

## 📊 性能优化技巧

### 1. 使用 useMemo 缓存计算结果

```javascript
const processedData = useMemo(() => {
  // 耗时的数据处理
  return expensiveCalculation(data);
}, [data]); // 只在 data 变化时重新计算
```

### 2. 避免在循环中使用函数

```javascript
// ❌ 不好
items.map((x) => cToF(x.temp));

// ✅ 好
const converter = unit === "c" ? (t) => t : cToF;
items.map((x) => converter(x.temp));
```

### 3. 防抖API调用

```javascript
const debouncedFetch = useCallback(
  debounce((coords) => fetchWeather(coords), 1000),
  [],
);
```

---

## 🧪 测试片段

### 测试温度转换

```javascript
test("Temperature conversion", () => {
  expect(cToF(0)).toBe(32);
  expect(cToF(100)).toBe(212);
  expect(cToF(-40)).toBe(-40);
});
```

### 测试天气代码

```javascript
test("Weather code text", () => {
  expect(weatherCodeText(0)).toBe("Clear");
  expect(weatherCodeText(null)).toBe("—");
});
```

---

## 🔗 有用的链接

- [Expo Location 文档](https://docs.expo.dev/versions/latest/sdk/location/)
- [Open-Meteo API](https://open-meteo.com/en/docs)
- [WMO 天气代码](https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM)

---

## 📞 获取帮助

遇到问题？

1. 检查控制台日志
2. 查看 [LOCATION_DATA_LAYER_GUIDE.md](./LOCATION_DATA_LAYER_GUIDE.md) 详细文档
3. 尝试 [HANDS_ON_TUTORIAL.md](./HANDS_ON_TUTORIAL.md) 中的练习
4. 与团队成员讨论

---

**记住：Location & Data Layer 是整个应用的基础！保持代码简洁、可靠、易维护。** 🎯
