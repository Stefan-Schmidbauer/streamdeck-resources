# Stream Deck Icon Style Guide

## General Specifications
- **Format**: SVG
- **Size**: 72x72px (ViewBox: 0 0 72 72)
- **Style**: Modern flat design
- **Background**: Transparent (optimized for the black Stream Deck background)

## Color Palette

### Main Colors (light elements)
- **Primary white**: `#ffffff` - for important main elements
- **Secondary white**: `#ecf0f1` - for text and details

### Accent Colors
- **Blue**: `#3498db` - for interactive elements, links, code syntax
- **Green**: `#2ecc71` - for positive actions, terminal prompt, success
- **Orange**: `#f39c12` - for warnings, highlights, buttons

### Dark Elements (contrast only)
- **Dark blue**: `#2c3e50` - for window/container backgrounds
- **Dark gray**: `#34495e` - for secondary backgrounds

## Design Principles

### Shapes
- **Flat shapes**: no shadows or 3D effects
- **Rounded corners**: rx="2" to rx="3" for soft edges
- **Clear geometry**: simple, recognizable basic shapes

### Lines and Strokes
- **Stroke width**: 2-3px for good visibility at 72px
- **Minimal detail**: show only essential elements
- **High contrast**: light elements on a transparent background

### Typography
- **Font family**: `monospace` for code elements
- **Font size**: 8-12px depending on context
- **Color**: according to the accent colors

## Icon Categories

### Applications
- **Windows**: frame in `#ecf0f1`, title bar in `#34495e`
- **Content**: colored accents depending on function
- **Example**: IDE with `#3498db` for code syntax

#### Workspace Icons (special case)
- **Standardized structure**: uniform frames and title bars for all workspace-related icons
- **Template available**: see `workspace/workspace-icon-guide.md` for detailed instructions
- **Distinctive features**: window buttons (orange/green/blue), uniform 56x44px frame
- **Examples**: `workspace_terminal.svg`, `workspace_ide.svg`, `workspace_browser.svg`

### Navigation
- **Arrows**: simple polygons in `#ecf0f1`
- **Buttons**: rounded rectangles, clear shapes
- **Example**: previous/next arrows

### Media Controls
- **Symbols**: standard icons (play, pause, etc.)
- **Color**: mainly `#ecf0f1`
- **Size**: clearly visible at 72px

### System/Overview
- **Grids**: even spacing, rounded corners
- **Highlight**: emphasize one element in an accent color
- **Example**: overview grid with one blue square

## Example Template

```svg
<svg viewBox="0 0 72 72" xmlns="http://www.w3.org/2000/svg">
  <!-- Main container -->
  <rect x="8" y="8" width="56" height="56" rx="3" fill="#2c3e50" stroke="#ecf0f1" stroke-width="2"/>
  
  <!-- Content/details -->
  <rect x="12" y="12" width="48" height="8" fill="#34495e"/>
  
  <!-- Accent elements -->
  <rect x="16" y="20" width="20" height="3" fill="#3498db"/>
  <rect x="16" y="26" width="16" height="3" fill="#2ecc71"/>
  <rect x="16" y="32" width="24" height="3" fill="#f39c12"/>
</svg>
```

## Quality Criteria
- ✅ Clearly recognizable at 72px
- ✅ High contrast against a black background
- ✅ Minimal, clear shapes
- ✅ Consistent use of color
- ✅ Scales down well (also works at smaller sizes)
