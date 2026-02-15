# 🎓 实战演练教程 - Location & Data Layer

## 目标

通过实际操作来深入理解 GPS 定位、API 调用和数据处理的完整流程。

---

## 📝 练习 1：测试现有功能

### Step 1.1: 启动应用

打开终端，运行：

```bash
npm start
```

然后按 `w` 启动 Web 版本（最简单）或按 `a` 启动 Android 模拟器。

### Step 1.2: 观察控制台输出

打开浏览器的开发者工具（F12），在 Console 中你会看到：

- GPS 定位的过程
- API 请求的 URL
- 返回的数据结构

### Step 1.3: 测试下拉刷新

在应用中下拉屏幕，观察：

- `refreshing` 状态变化
- 新的 API 请求
- 数据更新

### Step 1.4: 测试单位切换

点击温度单位按钮（°C / °F），观察：

- 温度值的变化
- 图表数据的更新

---

## 🔧 练习 2：添加调试日志

让我们给代码添加详细的日志，理解数据流向。

### Step 2.1: 在 `openMeteo.js` 添加日志

在 `fetchWeather` 函数中添加：

```javascript
export async function fetchWeather(coords) {
  const url = buildOpenMeteoUrl(coords);

  // 🔍 添加日志
  console.group("🌐 [API] Fetching Weather");
  console.log("📍 Coordinates:", coords);
  console.log("🔗 URL:", url);

  const res = await fetch(url);
  console.log("📡 Status:", res.status, res.statusText);

  if (!res.ok) {
    console.error("❌ API Error:", res.status);
    console.groupEnd();
    throw new Error(`API error: HTTP ${res.status}`);
  }

  const json = await res.json();
  console.log("📦 Data received:", {
    current: json.current ? "✓" : "✗",
    hourly: json.hourly?.time?.length || 0,
    daily: json.daily?.time?.length || 0,
  });
  console.groupEnd();

  return json;
}
```

### Step 2.2: 在 `useLocation.js` 添加日志

在 `detect` 函数中添加：

```javascript
const detect = async () => {
  console.group("📍 [Location] Detection Started");

  try {
    setError(null);
    setPlaceName("Detecting location…");

    console.log("🔐 Requesting permission...");
    const { status } = await Location.requestForegroundPermissionsAsync();
    console.log("🔐 Permission:", status);

    if (status !== "granted") {
      throw new Error("Location permission not granted.");
    }

    console.log("📡 Getting GPS position...");
    const pos = await Location.getCurrentPositionAsync({
      accuracy: Location.Accuracy.Balanced,
    });

    const { latitude, longitude } = pos.coords;
    console.log("✅ GPS:", { latitude, longitude });
    setCoords({ latitude, longitude });

    console.log("🏙️ Reverse geocoding...");
    const name = await reverseGeocodeName(latitude, longitude);
    console.log("✅ Place:", name || "Unknown");
    setPlaceName(name ?? "Your location");

    console.log("✅ Location detection complete!");
    console.groupEnd();
  } catch (e) {
    console.error("❌ Location detection failed:", e.message);
    console.log("📍 Using fallback coordinates");
    setCoords({ latitude: FALLBACK.latitude, longitude: FALLBACK.longitude });
    setPlaceName(FALLBACK.name);
    setError(`GPS not available. Using fallback.`);
    console.groupEnd();
  }
};
```

### Step 2.3: 在 `useWeather.js` 添加日志

```javascript
const load = async () => {
  if (!coords) {
    console.log("⏸️ [Weather] No coordinates, skipping fetch");
    return;
  }

  console.log("☁️ [Weather] Loading weather for:", coords);

  try {
    setError(null);
    const json = await fetchWeather(coords);
    setData(json);
    console.log("✅ [Weather] Data loaded successfully");
  } catch (e) {
    console.error("❌ [Weather] Failed:", e.message);
    setError(String(e?.message ?? e));
  }
};
```

### Step 2.4: 重启应用并观察

重新加载应用，在控制台中你会看到完整的数据流：

```
📍 [Location] Detection Started
  🔐 Requesting permission...
  🔐 Permission: granted
  📡 Getting GPS position...
  ✅ GPS: { latitude: 39.9042, longitude: 116.4074 }
  🏙️ Reverse geocoding...
  ✅ Place: Beijing, China
  ✅ Location detection complete!

☁️ [Weather] Loading weather for: { latitude: 39.9042, longitude: 116.4074 }

🌐 [API] Fetching Weather
  📍 Coordinates: { latitude: 39.9042, longitude: 116.4074 }
  🔗 URL: https://api.open-meteo.com/v1/forecast?latitude=39.9042&longitude=116.4074...
  📡 Status: 200 OK
  📦 Data received: { current: ✓, hourly: 168, daily: 7 }

✅ [Weather] Data loaded successfully
```

---

## 🚀 练习 3：添加新功能 - 风速等级

### Step 3.1: 在 `openMeteo.js` 添加风速等级函数

在文件末尾添加：

```javascript
/**
 * 将风速转换为蒲福风级描述
 * @param {number} windSpeed - 风速 (km/h)
 * @returns {object} - { level: 数字等级, description: 文字描述 }
 */
export function windSpeedLevel(windSpeed) {
  if (windSpeed == null) return { level: 0, description: "—" };

  // 蒲福风级 (Beaufort Scale)
  if (windSpeed < 1) return { level: 0, description: "Calm" };
  if (windSpeed < 6) return { level: 1, description: "Light air" };
  if (windSpeed < 12) return { level: 2, description: "Light breeze" };
  if (windSpeed < 20) return { level: 3, description: "Gentle breeze" };
  if (windSpeed < 29) return { level: 4, description: "Moderate breeze" };
  if (windSpeed < 39) return { level: 5, description: "Fresh breeze" };
  if (windSpeed < 50) return { level: 6, description: "Strong breeze" };
  if (windSpeed < 62) return { level: 7, description: "Near gale" };
  if (windSpeed < 75) return { level: 8, description: "Gale" };
  if (windSpeed < 89) return { level: 9, description: "Strong gale" };
  if (windSpeed < 103) return { level: 10, description: "Storm" };
  if (windSpeed < 118) return { level: 11, description: "Violent storm" };
  return { level: 12, description: "Hurricane" };
}
```

### Step 3.2: 测试这个函数

在浏览器控制台中测试：

```javascript
// 打开 http://localhost:8081 后，在控制台输入：

// 假设你已经导入了函数（实际使用时需要从模块导入）
const testWindSpeed = (speed) => {
  if (speed < 1) return "Calm";
  if (speed < 6) return "Light air";
  if (speed < 12) return "Light breeze";
  // ... 其他条件
  return "测试完成";
};

console.log(testWindSpeed(5)); // "Light air"
console.log(testWindSpeed(15)); // "Gentle breeze"
console.log(testWindSpeed(50)); // "Strong breeze"
```

### Step 3.3: 在 UI 中使用

打开 [app/index.js](../app/index.js)，找到 `CurrentCard` 的使用处，添加风速等级显示：

```javascript
import { windSpeedLevel } from "../weather/openMeteo";

// 在组件中计算风速等级
const windInfo = useMemo(() => {
  const speed = data?.current?.wind_speed_10m;
  if (!speed) return null;
  return windSpeedLevel(speed);
}, [data]);

// 然后在 UI 中显示
<Text>
  Wind: {data?.current?.wind_speed_10m} km/h ({windInfo?.description})
</Text>;
```

---

## 🎨 练习 4：添加温度颜色指示器

### Step 4.1: 创建温度颜色函数

在 `openMeteo.js` 添加：

```javascript
/**
 * 根据温度返回对应的颜色
 * @param {number} temp - 温度（°C）
 * @param {string} unit - 单位 ('c' 或 'f')
 * @returns {string} - 十六进制颜色值
 */
export function temperatureColor(temp, unit = "c") {
  // 如果是华氏度，先转回摄氏度
  const celsius = unit === "f" ? ((temp - 32) * 5) / 9 : temp;

  if (celsius < 0) return "#0066CC"; // 深蓝色（严寒）
  if (celsius < 10) return "#3399FF"; // 蓝色（寒冷）
  if (celsius < 15) return "#66CCFF"; // 浅蓝色（凉爽）
  if (celsius < 20) return "#99FF99"; // 浅绿色（舒适）
  if (celsius < 25) return "#FFFF66"; // 黄色（温暖）
  if (celsius < 30) return "#FFCC33"; // 橙色（炎热）
  if (celsius < 35) return "#FF9933"; // 深橙色（很热）
  return "#FF3333"; // 红色（酷热）
}
```

### Step 4.2: 创建一个温度指示器组件

创建新文件 `weather/TemperatureIndicator.js`:

```javascript
import { View, Text, StyleSheet } from "react-native";
import { temperatureColor } from "./openMeteo";

export function TemperatureIndicator({ temp, unit = "c" }) {
  const color = temperatureColor(temp, unit);

  return (
    <View style={[styles.container, { backgroundColor: color }]}>
      <Text style={styles.temp}>
        {temp.toFixed(1)}°{unit.toUpperCase()}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    borderRadius: 12,
    padding: 16,
    alignItems: "center",
    justifyContent: "center",
    minWidth: 80,
  },
  temp: {
    fontSize: 24,
    fontWeight: "bold",
    color: "#FFFFFF",
    textShadowColor: "rgba(0,0,0,0.3)",
    textShadowOffset: { width: 1, height: 1 },
    textShadowRadius: 2,
  },
});
```

---

## 🌍 练习 5：添加多城市支持

### Step 5.1: 创建城市管理 Hook

创建新文件 `weather/useFavoriteCities.js`:

```javascript
import AsyncStorage from "@react-native-async-storage/async-storage";
import { useEffect, useState } from "react";

const STORAGE_KEY = "favorite_cities";

export function useFavoriteCities() {
  const [cities, setCities] = useState([]);
  const [loading, setLoading] = useState(true);

  // 加载收藏的城市
  useEffect(() => {
    const load = async () => {
      try {
        const stored = await AsyncStorage.getItem(STORAGE_KEY);
        if (stored) {
          setCities(JSON.parse(stored));
        }
      } catch (e) {
        console.error("Failed to load cities:", e);
      } finally {
        setLoading(false);
      }
    };
    load();
  }, []);

  // 添加城市
  const addCity = async (city) => {
    // city: { name: "Beijing, China", latitude: 39.9042, longitude: 116.4074 }
    try {
      // 检查是否已存在
      const exists = cities.some(
        (c) => c.latitude === city.latitude && c.longitude === city.longitude,
      );

      if (exists) {
        console.log("City already in favorites");
        return false;
      }

      const newCities = [...cities, city];
      setCities(newCities);
      await AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(newCities));
      return true;
    } catch (e) {
      console.error("Failed to add city:", e);
      return false;
    }
  };

  // 删除城市
  const removeCity = async (latitude, longitude) => {
    try {
      const newCities = cities.filter(
        (c) => c.latitude !== latitude || c.longitude !== longitude,
      );
      setCities(newCities);
      await AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(newCities));
      return true;
    } catch (e) {
      console.error("Failed to remove city:", e);
      return false;
    }
  };

  // 检查城市是否已收藏
  const isFavorite = (latitude, longitude) => {
    return cities.some(
      (c) => c.latitude === latitude && c.longitude === longitude,
    );
  };

  return {
    cities,
    loading,
    addCity,
    removeCity,
    isFavorite,
  };
}
```

### Step 5.2: 使用示例

在主屏幕中使用：

```javascript
import { useFavoriteCities } from "../weather/useFavoriteCities";

function HomeScreen() {
  const { coords, placeName } = useLocation();
  const { cities, addCity, removeCity, isFavorite } = useFavoriteCities();

  const handleToggleFavorite = () => {
    if (isFavorite(coords.latitude, coords.longitude)) {
      removeCity(coords.latitude, coords.longitude);
    } else {
      addCity({
        name: placeName,
        latitude: coords.latitude,
        longitude: coords.longitude,
      });
    }
  };

  return (
    <View>
      <TouchableOpacity onPress={handleToggleFavorite}>
        <Text>{isFavorite(coords.latitude, coords.longitude) ? "★" : "☆"}</Text>
      </TouchableOpacity>
      {/* 显示收藏的城市列表 */}
      {cities.map((city) => (
        <Text key={`${city.latitude}-${city.longitude}`}>{city.name}</Text>
      ))}
    </View>
  );
}
```

---

## 📊 练习 6：数据处理和转换

### Step 6.1: 理解数据转换流程

让我们追踪一条温度数据从 API 到 UI 的完整路径：

```javascript
// 1. API 返回原始数据
{
  hourly: {
    time: ["2026-01-29T00:00", "2026-01-29T01:00", ...],
    temperature_2m: [15.5, 15.2, 14.8, ...]
  }
}

// 2. 在 app/index.js 中处理
const hourlyItems = useMemo(() => {
  if (!data?.hourly?.time) return [];

  const { time, temperature_2m } = data.hourly;
  const items = [];

  for (let i = 0; i < 24; i++) {
    const tempC = temperature_2m[i];        // 15.5
    const temp = unit === "c"
      ? tempC                               // 15.5 (如果用户选择°C)
      : cToF(tempC);                        // 59.9 (如果用户选择°F)

    items.push({
      time: time[i],                        // "2026-01-29T00:00"
      label: formatHour(time[i]),           // "00:00"
      temp,                                 // 15.5 或 59.9
    });
  }

  return items;
}, [data, unit]);

// 3. 转换为图表数据
const hourlyChartData = useMemo(() =>
  hourlyItems.map((x, idx) => ({
    x: idx,                                 // 0, 1, 2, ...
    y: x.temp,                              // 15.5
    label: `${x.label}\n${x.temp.toFixed(1)} ${chipLabel(unit)}`
                                            // "00:00\n15.5 °C"
  })),
  [hourlyItems, unit]
);

// 4. 传递给图表组件
<ChartCard hourlyChartData={hourlyChartData} />
```

### Step 6.2: 创建数据转换工具函数

在 `openMeteo.js` 中添加：

```javascript
/**
 * 将 API 数据转换为 UI 可用的格式
 * @param {object} apiData - 从 fetchWeather 返回的原始数据
 * @param {string} unit - 温度单位 ('c' 或 'f')
 * @returns {object} - 格式化后的数据
 */
export function transformWeatherData(apiData, unit = "c") {
  if (!apiData) return null;

  // 转换当前天气
  const current = apiData.current
    ? {
        temp:
          unit === "c"
            ? apiData.current.temperature_2m
            : cToF(apiData.current.temperature_2m),
        feelsLike:
          unit === "c"
            ? apiData.current.apparent_temperature
            : cToF(apiData.current.apparent_temperature),
        humidity: apiData.current.relative_humidity_2m,
        windSpeed: apiData.current.wind_speed_10m,
        weatherCode: apiData.current.weather_code,
        weatherText: weatherCodeText(apiData.current.weather_code),
      }
    : null;

  // 转换逐小时数据
  const hourly = apiData.hourly?.time
    ? apiData.hourly.time.slice(0, 24).map((time, i) => ({
        time,
        hour: formatHour(time),
        temp:
          unit === "c"
            ? apiData.hourly.temperature_2m[i]
            : cToF(apiData.hourly.temperature_2m[i]),
        precipitation: apiData.hourly.precipitation_probability?.[i] ?? null,
        windSpeed: apiData.hourly.wind_speed_10m?.[i] ?? null,
      }))
    : [];

  // 转换每日数据
  const daily = apiData.daily?.time
    ? apiData.daily.time.map((day, i) => ({
        day,
        date: formatDay(day),
        maxTemp:
          unit === "c"
            ? apiData.daily.temperature_2m_max[i]
            : cToF(apiData.daily.temperature_2m_max[i]),
        minTemp:
          unit === "c"
            ? apiData.daily.temperature_2m_min[i]
            : cToF(apiData.daily.temperature_2m_min[i]),
        precipitation: apiData.daily.precipitation_sum?.[i] ?? null,
        weatherCode: apiData.daily.weather_code?.[i] ?? null,
        weatherText: weatherCodeText(apiData.daily.weather_code?.[i]),
      }))
    : [];

  return { current, hourly, daily };
}
```

### Step 6.3: 简化主组件

使用新的转换函数简化 `app/index.js`:

```javascript
import { transformWeatherData } from "../weather/openMeteo";

export default function HomeScreen() {
  const [unit, setUnit] = useState("c");
  const { coords, placeName, locationError, redetect } = useLocation();
  const { data, error: apiError, refreshing, refresh } = useWeather(coords);

  // 🎯 使用转换函数，代码更简洁！
  const weatherData = useMemo(
    () => transformWeatherData(data, unit),
    [data, unit],
  );

  return (
    <ScrollView>
      {/* 现在可以直接使用 weatherData.current, weatherData.hourly 等 */}
      <Text>
        {weatherData?.current?.temp}°{unit.toUpperCase()}
      </Text>
      <Text>{weatherData?.current?.weatherText}</Text>
    </ScrollView>
  );
}
```

---

## 🧪 练习 7：单元测试

### Step 7.1: 测试单位转换

创建测试文件 `weather/__tests__/openMeteo.test.js`:

```javascript
import { cToF, formatHour, formatDay, weatherCodeText } from "../openMeteo";

describe("openMeteo utilities", () => {
  test("cToF converts Celsius to Fahrenheit correctly", () => {
    expect(cToF(0)).toBe(32);
    expect(cToF(100)).toBe(212);
    expect(cToF(25)).toBe(77);
    expect(cToF(-40)).toBe(-40);
  });

  test("formatHour extracts time from ISO string", () => {
    expect(formatHour("2026-01-29T14:30")).toBe("14:30");
    expect(formatHour("2026-01-29T00:00")).toBe("00:00");
    expect(formatHour("2026-01-29T23:59")).toBe("23:59");
  });

  test("formatDay formats date correctly", () => {
    expect(formatDay("2026-01-29")).toBe("29/01");
    expect(formatDay("2026-12-31")).toBe("31/12");
  });

  test("weatherCodeText returns correct description", () => {
    expect(weatherCodeText(0)).toBe("Clear");
    expect(weatherCodeText(61)).toBe("Slight rain");
    expect(weatherCodeText(95)).toBe("Thunderstorm");
    expect(weatherCodeText(null)).toBe("—");
    expect(weatherCodeText(999)).toContain("Code 999");
  });
});
```

运行测试：

```bash
npm test
```

---

## 🎯 练习 8：性能优化

### Step 8.1: 避免不必要的 API 调用

在 `useWeather.js` 中添加防抖：

```javascript
import { useEffect, useState, useRef } from "react";
import { fetchWeather } from "./openMeteo";

export function useWeather(coords) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [refreshing, setRefreshing] = useState(false);

  // 使用 ref 跟踪上次请求的坐标
  const lastCoordsRef = useRef(null);

  const load = async () => {
    if (!coords) return;

    // 🎯 优化：检查坐标是否真的变化了
    const currentCoords = `${coords.latitude},${coords.longitude}`;
    if (lastCoordsRef.current === currentCoords && data) {
      console.log("⏭️ [Weather] Coordinates unchanged, skipping fetch");
      return;
    }

    lastCoordsRef.current = currentCoords;

    try {
      setError(null);
      const json = await fetchWeather(coords);
      setData(json);
    } catch (e) {
      setError(String(e?.message ?? e));
    }
  };

  useEffect(() => {
    load();
  }, [coords?.latitude, coords?.longitude]);

  const refresh = async () => {
    if (!coords) return;
    setRefreshing(true);

    // 强制重新加载，忽略缓存
    lastCoordsRef.current = null;

    try {
      await load();
    } finally {
      setRefreshing(false);
    }
  };

  return { data, error, refreshing, refresh, reload: load };
}
```

---

## 📝 总结检查清单

完成以上练习后，你应该能够：

- ✅ 理解 GPS 定位的完整流程
- ✅ 知道如何请求和处理权限
- ✅ 掌握反向地理编码的使用
- ✅ 理解 API 请求的构建和数据获取
- ✅ 熟练进行数据转换和格式化
- ✅ 能够添加调试日志追踪数据流
- ✅ 会实现新的工具函数（风速等级、温度颜色等）
- ✅ 了解如何优化性能（防抖、缓存）
- ✅ 能够编写基本的单元测试

---

## 🚀 下一步

现在你已经掌握了 Location & Data Layer 的核心知识！接下来可以：

1. **实现更多功能**：
   - 添加空气质量监测
   - 支持多语言
   - 添加天气预警

2. **优化现有代码**：
   - 添加更完善的错误处理
   - 实现数据缓存机制
   - 优化 API 调用频率

3. **与团队协作**：
   - 向 UI 层开发者提供清晰的数据接口
   - 编写 API 文档
   - 进行代码审查

4. **学习更多**：
   - React Native 性能优化
   - TypeScript 类型安全
   - 测试驱动开发 (TDD)

---

## 💡 提示

- 多使用 `console.log` 理解数据流
- 尝试修改代码并观察结果
- 遇到问题查看官方文档
- 与团队成员讨论最佳实践

祝你学习愉快！🎉
