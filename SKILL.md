---
name: uniwind
description: "UniWind (Tailwind CSS v4 for React Native) styling guide covering className prop, withUniwind HOC, responsive/dark/platform modifiers, animations, theming, safe area utilities, and useResolveClassNames. Use this skill whenever writing or modifying React Native styles with UniWind or Tailwind classes in Expo — even for simple tasks like 'style this component' or 'add dark mode' — because it contains critical differences from web Tailwind (no hover, no pseudo-elements, withUniwind required for third-party components) that cause silent failures if ignored. Also use when migrating from NativeWind v4/v5 to UniWind, configuring Metro/global.css for UniWind, or integrating UniWind with HeroUI Native. Triggers on: uniwind, className in React Native, withUniwind, useResolveClassNames, Tailwind in Expo, react-native-css, dark mode in React Native, responsive React Native styles, platform-specific styles ios: android: web:, mobile Tailwind, NativeWind migration."
---

# UniWind — Tailwind CSS v4 for React Native

UniWind provides build-time Tailwind CSS bindings for React Native. It replaces NativeWind and uses standard Tailwind v4 syntax via `className` props on React Native components. Styles are computed at build time for maximum performance.

**UniWind is NOT web Tailwind.** Several web concepts do not exist in React Native. Read the "Unsupported Classes" section before writing any styles.

## Setup

### 1. Install packages

```bash
pnpm add uniwind tailwindcss
```

### 2. Create `global.css`

```css
@import "tailwindcss";
@import "uniwind";
```

Place this file where your Metro config can reference it (e.g., `./src/global.css`).

### 3. Configure Metro

`withUniwindConfig` **must be the outermost wrapper** — this is the single most common setup mistake.

```js
// metro.config.js
const { getDefaultConfig } = require("expo/metro-config");
const { withUniwindConfig } = require("uniwind/metro");

const config = getDefaultConfig(__dirname);

// withUniwindConfig MUST wrap everything else
module.exports = withUniwindConfig(config, {
  cssEntryFile: "./src/global.css",
  // optional: auto-generate type definitions for className
  dtsFile: "./src/uniwind-types.d.ts",
});
```

Wrong ordering silently breaks all styles:

```js
// WRONG — UniWind is inner
module.exports = withOtherConfig(
  withUniwindConfig(config, { cssEntryFile: "./src/global.css" }),
  options
);

// CORRECT — UniWind is outermost
module.exports = withUniwindConfig(
  withOtherConfig(config, options),
  { cssEntryFile: "./src/global.css" }
);
```

### 4. Import CSS in root layout

```tsx
// app/_layout.tsx
import "../src/global.css"; // must be at the top

export default function RootLayout() {
  // layout code
}
```

## Core Styling

### className prop

React Native core components (`View`, `Text`, `Pressable`, `ScrollView`, `Image`, `TextInput`) accept `className` directly:

```tsx
import { View, Text } from "react-native";

export const Card = () => (
  <View className="bg-white p-6 rounded-lg shadow-sm">
    <Text className="text-lg font-bold text-gray-900">Title</Text>
    <Text className="text-sm text-gray-600 mt-2">Description</Text>
  </View>
);
```

### Dynamic classes

Use template literals or conditional logic — same as web Tailwind:

```tsx
<View className={`p-4 rounded-lg ${isActive ? "bg-blue-500" : "bg-gray-200"}`}>
  <Text className={`font-semibold ${isActive ? "text-white" : "text-gray-800"}`}>
    Status
  </Text>
</View>
```

### Style specificity

Inline `style` always overrides `className`:

```tsx
// Inline style wins — backgroundColor will be blue, not red
<View className="bg-red-500" style={{ backgroundColor: "blue" }} />
```

## withUniwind — Third-Party Components

Third-party components (anything not from `react-native` core) do NOT support `className` by default. Wrap them with `withUniwind`:

```tsx
import { withUniwind } from "uniwind";
import { SafeAreaView } from "react-native-safe-area-context";

const StyledSafeAreaView = withUniwind(SafeAreaView);

// Now className works
<StyledSafeAreaView className="flex-1 bg-background">
  {/* content */}
</StyledSafeAreaView>
```

### Mapping specific props

`withUniwind` can map className values to specific component props:

```tsx
import { withUniwind } from "uniwind";
import { ProgressBar } from "some-library";

const StyledProgressBar = withUniwind(ProgressBar, {
  width: {
    fromClassName: "widthClassName",
    styleProperty: "width",
  },
});

// widthClassName resolves to a numeric width prop
<StyledProgressBar widthClassName="w-64" progress={0.5} />
```

### Auto-mapped color props

Color-related props get automatic `*ClassName` variants using `accent-*` classes:

```tsx
import { withUniwind } from "uniwind";
import { ActivityIndicator } from "react-native";

const StyledIndicator = withUniwind(ActivityIndicator);

<StyledIndicator
  colorClassName="accent-blue-500 dark:accent-blue-300"
  size="large"
/>
```

### Mapping entire style objects

Omit `styleProperty` to pass the full resolved style object:

```tsx
const StyledCustom = withUniwind(CustomComponent, {
  containerStyle: {
    fromClassName: "containerClassName",
  },
});

// containerStyle receives { padding: 16, backgroundColor: '...', borderRadius: 8 }
<StyledCustom containerClassName="p-4 bg-red-500 rounded-lg" />
```

## useResolveClassNames — When You Need Style Objects

There is no `tw()` function in UniWind. When you need a style object instead of a className string (e.g., for libraries that only accept `style` props, or for `react-navigation` theme config), use `useResolveClassNames`:

```tsx
import { useResolveClassNames } from "uniwind";
import { View, StyleSheet } from "react-native";

export const MyComponent = () => {
  const tailwindStyles = useResolveClassNames("bg-red-500 p-4 rounded-lg");

  // Can combine with StyleSheet
  const customStyles = StyleSheet.create({
    shadow: {
      shadowColor: "#000",
      shadowOffset: { width: 0, height: 2 },
      shadowOpacity: 0.25,
      shadowRadius: 3.84,
      elevation: 5,
    },
  });

  return <View style={[tailwindStyles, customStyles.shadow]} />;
};
```

This is a React hook — it must be called inside a component or custom hook.

## Responsive Modifiers

Standard Tailwind breakpoint prefixes work by screen width:

```tsx
<View className="p-4 sm:p-6 lg:p-8 bg-white rounded-lg">
  <Text className="text-base sm:text-lg lg:text-xl font-bold">
    Responsive Typography
  </Text>
</View>
```

Default breakpoints: `sm` (640px), `md` (768px), `lg` (1024px), `xl` (1280px), `2xl` (1536px).

Override in `global.css`:

```css
@theme {
  --breakpoint-sm: 576px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 992px;
  --breakpoint-xl: 1200px;
  --breakpoint-2xl: 1400px;
}
```

## Dark Mode

Use the `dark:` variant. Responds to the device's color scheme automatically:

```tsx
<View className="bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700 p-6 rounded-lg">
  <Text className="text-gray-900 dark:text-white text-lg font-bold">
    Card Title
  </Text>
  <Text className="text-gray-600 dark:text-gray-300 mt-2">
    Adapts to theme automatically
  </Text>
</View>
```

### Theme-aware CSS variables

Define light/dark variants in `global.css`:

```css
@layer theme {
  :root {
    --font-sans: "Inter";

    @variant dark {
      --color-background: #000000;
      --color-foreground: #ffffff;
    }

    @variant light {
      --color-background: #ffffff;
      --color-foreground: #000000;
    }

    @media ios {
      --font-sans: "SF Pro Text";
    }

    @media android {
      --font-sans: "Roboto";
    }
  }
}
```

## Platform-Specific Styles

Target specific platforms with `ios:`, `android:`, `web:` prefixes:

```tsx
<View className="ios:bg-blue-500 android:bg-green-500 web:bg-red-500" />

<Text className="ios:font-['SF_Pro_Text'] android:font-['Roboto'] text-base">
  Platform-specific font
</Text>
```

Use platform variants in CSS too:

```css
@theme {
  @media ios {
    --font-sans: "SF Pro Text";
  }
  @media android {
    --font-sans: "Roboto";
  }
}
```

## Unsupported Classes — Critical Differences from Web Tailwind

These web-only classes are **silently ignored** in React Native. Using them is not an error — they just do nothing, which makes bugs hard to find:

| Category | Unsupported | Use Instead |
|---|---|---|
| **Hover/Focus** | `hover:*`, `focus:*`, `visited:*` | `active:*` on `Pressable`, or toggle classes via state |
| **Pseudo-elements** | `before:*`, `after:*`, `placeholder:*` | Render actual child components |
| **Media queries** | `print:*`, `screen:*` | Platform variants: `ios:*`, `android:*`, `web:*` |
| **Layout** | `float-*`, `clear-*`, `columns-*` | Use `flex` layout (React Native is flexbox-only) |
| **Break** | `break-before-*`, `break-after-*`, `break-inside-*` | N/A |

### Interactive states the right way

Instead of `hover:bg-blue-600`, use `Pressable` with `active:` or conditional classes:

```tsx
import { Pressable, Text } from "react-native";

// active: variant triggers on press (Pressable only)
<Pressable className="bg-blue-500 active:bg-blue-600 active:scale-95 transition-all duration-150 px-6 py-3 rounded-lg">
  <Text className="text-white font-semibold">Press Me</Text>
</Pressable>
```

For more complex state:

```tsx
<Pressable
  onPress={handlePress}
  className={({ pressed }) =>
    `px-6 py-3 rounded-lg ${pressed ? "bg-blue-600 scale-95" : "bg-blue-500"}`
  }
>
  {({ pressed }) => (
    <Text className={`font-semibold ${pressed ? "text-blue-100" : "text-white"}`}>
      Press Me
    </Text>
  )}
</Pressable>
```

## Animations

### Transitions (state-driven)

Apply smooth transitions when className values change:

```tsx
// Transition colors on press
<Pressable className="size-32 bg-base rounded-xl active:bg-primary transition-colors duration-500" />

// Transition opacity
<View className={`size-32 bg-sky-800 rounded transition-opacity duration-1000 ${isVisible ? "opacity-100" : "opacity-0"}`} />

// Transition transforms
<View className={`size-32 bg-sky-800 rounded transition-transform duration-1000 ${isLeft ? "-translate-x-full" : "translate-x-full"}`} />

// Transition everything
<View className={`size-32 rounded transition-all duration-1000 border-8 ${state ? "-translate-x-full bg-lime-500 rounded-[64px]" : "translate-x-full bg-red-500 rounded-none"}`} />
```

Supported timing functions: `ease-linear`, `ease-in`, `ease-out`, `ease-in-out`. Delay via `delay-*` classes.

### Keyframe animations (with Reanimated)

Built-in animation classes work with `react-native-reanimated`:

```tsx
<View className="size-32 bg-lime-500 rounded animate-spin" />
<View className="size-32 bg-lime-500 rounded animate-bounce" />
<View className="size-32 bg-lime-500 rounded animate-pulse" />
<View className="size-32 bg-lime-500 rounded animate-ping" />
```

Note: `animate-spin` on `Text` components only works on iOS (Reanimated limitation on Android).

### Custom animations

```tsx
<View className="animate-fade-in duration-300 ease-in-out">
  <Text className="animate-slide-up delay-100">Animated content</Text>
</View>
```

## Theming

### Custom design tokens

Define in `global.css` using Tailwind v4's `@theme` directive:

```css
@import "tailwindcss";
@import "uniwind";

@theme {
  --text-base: 15px;
  --spacing-1: 4px;
  --spacing-2: 8px;
  --spacing-4: 16px;

  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;

  --color-primary: #3b82f6;
  --color-secondary: #8b5cf6;
  --color-accent: #ec4899;

  --color-brand-50: #eff6ff;
  --color-brand-500: #3b82f6;
  --color-brand-900: #1e3a8a;
}
```

Use directly as Tailwind utilities without `var()`:
- `--color-primary` becomes `bg-primary`, `text-primary`, `border-primary`
- `--color-brand-500` becomes `bg-brand-500`, `text-brand-500`

### Static CSS variables (JS-only values)

For values needed only in JavaScript (not in className):

```css
@theme static {
  --chart-line-width: 2;
  --chart-dot-radius: 4;
}
```

Access in components with `useCSSVariable`:

```tsx
import { useCSSVariable } from "uniwind";

const lineWidth = useCSSVariable("--chart-line-width");
```

### Runtime theme updates

```tsx
import { Uniwind } from "uniwind";

Uniwind.updateCSSVariables("light", {
  "--color-primary": "#3b82f6",
  "--spacing": 16,
  "--radius-sm": 8,
});

Uniwind.updateCSSVariables("dark", {
  "--color-primary": "#4ecdc4",
  "--color-background": "#1a1a2e",
});
```

## Safe Area

Install `react-native-safe-area-context` and wire up insets:

```tsx
import { SafeAreaListener } from "react-native-safe-area-context";
import { Uniwind } from "uniwind";

export const Root = () => (
  <SafeAreaListener
    onChange={({ insets }) => {
      Uniwind.updateInsets(insets);
    }}
  >
    {/* app content */}
  </SafeAreaListener>
);
```

Then use safe area classes: `p-safe`, `m-safe`, `pt-safe`, `pb-safe`, `safe-*`, `safe-or-*`, `safe-offset-*`.

## Migration from NativeWind

If migrating from NativeWind v4/v5 to UniWind:

1. **Install UniWind**, remove NativeWind: `pnpm add uniwind && pnpm remove nativewind`
2. **Remove NativeWind Babel preset** from `babel.config.js` — UniWind does not use Babel
3. **Update Metro config**: Replace `withNativeWind(...)` with `withUniwindConfig(...)` as outermost wrapper
4. **Update global.css**: Replace NativeWind imports with `@import "tailwindcss"; @import "uniwind";`
5. **Replace `cssInterop`** with `withUniwind` for third-party component styling
6. **No `tw()` function**: UniWind uses `className` directly; use `useResolveClassNames` if you need style objects

### Key API differences

| NativeWind | UniWind |
|---|---|
| `cssInterop(Component)` | `withUniwind(Component)` |
| `remapProps` | `withUniwind(Component, { prop: { fromClassName, styleProperty } })` |
| Babel preset required | No Babel — Metro plugin only |
| `withNativeWind()` in Metro | `withUniwindConfig()` in Metro (must be outermost) |
| `vars()` for CSS variables | `useCSSVariable()` hook |

## Integration with HeroUI Native

HeroUI Native components are already styled with UniWind internally. When using them:

- HeroUI Native components accept `className` for layout/spacing overrides
- Use `withUniwind` only for non-HeroUI third-party components
- Theme colors defined in `global.css` apply to both HeroUI Native and custom components
- HeroUI Native uses HSL color format — define theme colors accordingly

## Quick Reference

```
className="..."              Direct styling on RN core components
withUniwind(Component)       Enable className for third-party components
useResolveClassNames("...")  Get style object from class string (hook)
useCSSVariable("--name")    Read a CSS variable value in JS
Uniwind.updateInsets(insets) Wire up safe area insets
Uniwind.updateCSSVariables() Runtime theme updates

dark:*                       Dark mode variant
ios:* / android:* / web:*   Platform-specific
sm: / md: / lg: / xl:       Responsive breakpoints
active:*                     Press state (Pressable only)

animate-spin/bounce/pulse/ping  Keyframe animations
transition-all/colors/opacity   State transitions
duration-* / delay-* / ease-*   Timing control
```
