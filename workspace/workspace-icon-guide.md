# Workspace Icon Creation Guide

This guide shows how to create new workspace icons in the standardized style.

## Standard Template

Every workspace icon follows this uniform structure:

```svg
<svg viewBox="0 0 72 72" xmlns="http://www.w3.org/2000/svg">
  <!-- Title bar (dark gray) -->
  <rect x="8" y="6" width="56" height="8" rx="3" fill="#34495e"/>
  <rect x="8" y="12" width="56" height="2" fill="#34495e"/>
  
  <!-- Window buttons (standard colors, left-aligned) -->
  <circle cx="14" cy="10" r="1.5" fill="#f39c12"/>
  <circle cx="18" cy="10" r="1.5" fill="#2ecc71"/>
  <circle cx="22" cy="10" r="1.5" fill="#3498db"/>
  
  <!-- HERE: application-specific content -->
  <!-- [space for the workspace's individual elements] -->
  
  <!-- Outer frame (ALWAYS the last element!) -->
  <rect x="8" y="6" width="56" height="44" rx="3" fill="none" stroke="#ecf0f1" stroke-width="2"/>
</svg>
```

## Standardized Specifications

### Frame & Layout
- **ViewBox**: `0 0 72 72`
- **Outer frame**: position `x="8" y="6"`, size `56x44px`
- **Title bar**: height 8px + 2px separator
- **Content area**: `y="16"` to `y="48"` (32px of height available)

### Colors (from the style guide)
- **Frame**: `stroke="#ecf0f1" stroke-width="2"`
- **Title bar**: `fill="#34495e"`
- **Window buttons**: orange `#f39c12`, green `#2ecc71`, blue `#3498db`
- **Content**: use the color palette from `../icon-style-guide-flat.md`

### Window Buttons
- **Position**: `cx="14,18,22" cy="10" r="1.5"`
- **Order**: orange, green, blue (left to right)

## Step-by-Step Guide

### 1. Copy the template
Start with the standard template above.

### 2. Add application-specific content
Between the window buttons and the outer frame:

**Examples for different workspace types:**

#### Terminal/Console
```svg
<text x="14" y="32" fill="#2ecc71" font-family="monospace" font-size="12" font-weight="bold">$</text>
<rect x="22" y="26" width="18" height="2" fill="#ecf0f1"/>
<rect x="42" y="26" width="2" height="2" fill="#ffffff"/>
```

#### Code Editor/IDE
```svg
<text x="36" y="36" fill="#3498db" font-family="monospace" font-size="16" font-weight="bold" text-anchor="middle">&lt;/&gt;</text>
<rect x="14" y="42" width="16" height="2" fill="#ecf0f1"/>
<rect x="18" y="46" width="12" height="2" fill="#2ecc71"/>
```

#### Browser
```svg
<rect x="28" y="14" width="32" height="4" rx="1" fill="#ecf0f1"/>
<circle cx="36" cy="36" r="10" fill="none" stroke="#3498db" stroke-width="2"/>
<line x1="36" y1="26" x2="36" y2="46" stroke="#3498db" stroke-width="1.5"/>
```

#### Presentation
```svg
<rect x="14" y="26" width="44" height="26" rx="2" fill="#ecf0f1"/>
<rect x="16" y="28" width="40" height="22" fill="#2c3e50"/>
<circle cx="44" cy="38" r="6" fill="#f39c12"/>
<rect x="34" y="52" width="4" height="2" fill="#ecf0f1"/>
```

### 3. Follow the design principles

#### Proportions
- Use the available space efficiently (16px to 48px on the y-axis)
- Keep spacing symmetrical
- Use rounded corners (`rx="1"` to `rx="3"`)

#### Use colors deliberately
- **Main elements**: `#ecf0f1` (light gray)
- **Accents**: `#3498db` (blue), `#2ecc71` (green), `#f39c12` (orange)
- **Containers**: `#2c3e50` (dark), `#34495e` (medium)

#### Recognizable symbols
- Use characteristic elements of the application
- Keep details minimal but meaningful
- Test legibility at 72px

### 4. Mind the element order
**CRITICAL**: the outer frame must ALWAYS be the last element:
```svg
<rect x="8" y="6" width="56" height="44" rx="3" fill="none" stroke="#ecf0f1" stroke-width="2"/>
```

### 5. Save the file
- **File name**: `workspace_[application].svg`
- **First save as**: `workspace_[application].svg.deleteme`
- **Then rename to**: `workspace_[application].svg`

## Examples for More Workspace Types

### Database Tool
```svg
<!-- Database cylinder -->
<ellipse cx="36" cy="28" rx="12" ry="4" fill="#3498db"/>
<rect x="24" y="28" width="24" height="16" fill="#3498db"/>
<ellipse cx="36" cy="44" rx="12" ry="4" fill="#2ecc71"/>
```

### Email Client
```svg
<!-- Envelope -->
<rect x="18" y="30" width="36" height="24" rx="2" fill="#ecf0f1"/>
<path d="M18 32 L36 42 L54 32" stroke="#3498db" stroke-width="2" fill="none"/>
```

### Chat/Messaging
```svg
<!-- Speech bubble -->
<rect x="16" y="26" width="32" height="20" rx="4" fill="#2ecc71"/>
<path d="M20 46 L16 50 L24 46" fill="#2ecc71"/>
<rect x="20" y="32" width="20" height="2" fill="#ffffff"/>
```

### Design Tool
```svg
<!-- Artboard with shapes -->
<rect x="16" y="26" width="40" height="24" rx="2" fill="#ecf0f1"/>
<circle cx="28" cy="36" r="4" fill="#3498db"/>
<rect x="36" y="32" width="8" height="8" fill="#f39c12"/>
```

## Quality Check

Check before finalizing:
- ✅ Frame is the last element in the SVG
- ✅ Colors match the style guide
- ✅ ViewBox is 72x72px
- ✅ Proportions are balanced
- ✅ Icon is clearly recognizable at 72px
- ✅ File name follows the convention: `workspace_[name].svg`
