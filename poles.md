# Dark Reader's Magnetic Poles Color System

Dark Reader transforms webpage colors using a "magnetic poles" approach where two reference colors pull all other colors toward them.

## The Two Poles

Every theme defines two pole colors:

- **Background Pole** (`darkSchemeBackgroundColor`) - Target for backgrounds, e.g., `#181a1b`
- **Text Pole** (`darkSchemeTextColor`) - Target for text, e.g., `#e8e6e3`

## How Transformation Works

Colors are converted to HSL (Hue, Saturation, Lightness) and transformed based on their distance from neutral:

### Background Colors
1. **Lightness** is scaled down toward the pole's lightness
2. **Neutral colors** (grays, whites) adopt the pole's hue and saturation
3. **Saturated colors** keep their original hue but adjust lightness

### Text Colors
1. **Lightness** is scaled up to ensure contrast
2. **Neutral text** adopts the pole's hue characteristics
3. **Colored text** preserves hue while adjusting for readability

## Custom Color Themes (e.g., Blue)

To create a blue theme, set the background pole to a blue color:

```
darkSchemeBackgroundColor: '#1a1a2e'  // Dark blue
darkSchemeTextColor: '#e8e6e3'        // Light gray
```

What happens:

1. The pole's HSL is extracted (hue ~240°, some saturation, low lightness)
2. White backgrounds (`#ffffff`) become dark blue (`#1a1a2e`)
3. Light grays shift toward the blue hue
4. Already-saturated colors (red buttons, green links) keep their hue but darken appropriately

## Key Code Locations

| Component | File | Lines |
|-----------|------|-------|
| Theme definition | `src/definitions.d.ts` | 61-82 |
| Background transform | `src/inject/dynamic-theme/modify-colors.ts` | 145-185 |
| Text transform | `src/inject/dynamic-theme/modify-colors.ts` | 216-251 |
| Predefined schemes | `src/config/color-schemes.drconf` | - |

## Why "Magnetic"?

Neutral colors (low saturation) are strongly attracted to the poles - they fully adopt the pole's hue. Saturated colors resist - they keep their identity but shift lightness to fit the theme. This preserves semantic meaning (red = error, green = success) while creating cohesive themes.
