# TEPA.swiss DESIGN SYSTEM & TEMPLATE

**VERSION:** 1.0  
**STATUS:** Master Design Template for All Slides  
**LOCKED:** Yes - Use this for all future slides

---

## 1. COLOR PALETTE

### Primary Colors
- **Swiss Red:** #FF0000 (Headlines, CTAs, Accents, Borders)
- **Black:** #000000 (Text, Strong elements)
- **Dark Gray:** #333333 (Body text, Secondary text)
- **Light Gray:** #F5F5F5 (Backgrounds, Subtle elements)
- **White:** #FFFFFF (Main background)

### Usage Rules
- Red for emphasis, CTAs, section titles
- Black for main headlines
- Dark Gray for body text
- Light Gray for background containers
- White for main slide background

---

## 2. TYPOGRAPHY

### Font Family
- **Primary:** Helvetica Neue, Helvetica, Arial, sans-serif
- **Fallback:** Arial, sans-serif

### Font Sizes & Weights

| Element | Size | Weight | Color | Usage |
|---------|------|--------|-------|-------|
| Main Title (Slide Title) | 56px | Bold (800) | #000000 | Page headlines |
| Section Heading | 28px | Bold (700) | #333333 | Major sections |
| Subsection | 18px | Bold (700) | #000000 | Sub-sections |
| Body Text | 16px | Regular (400) | #333333 | Main content |
| Small Text | 14px | Regular (400) | #666666 | Captions, labels |
| Label/Tag | 12px | Bold (700) | #000000 | Tags, badges |
| CTA Button | 16px | Bold (700) | #FFFFFF | Button text |

### Line Height
- Headlines: 1.0 (tight)
- Body: 1.4 (comfortable reading)
- Small text: 1.3

---

## 3. SPACING & LAYOUT

### Page Dimensions
- **Width:** 1280px
- **Height:** 720px (min-height, no overflow)
- **Aspect Ratio:** 16:9

### Margins & Padding
- **Page Padding:** 60px (all sides)
- **Section Spacing:** 20px between major sections
- **Element Spacing:** 10-15px between elements
- **Bottom Padding:** 41px (to maintain 720px total)

### Grid System
- **Columns:** 12-column flexible grid
- **Gap:** 20-30px between columns
- **Alignment:** Left-aligned primary, centered CTAs

---

## 4. COMPONENT STYLES

### Header Block (Every Slide)
```
- Left border: 10px solid #FF0000
- Left padding: 30px
- Margin bottom: 20px
- H1: 56px, Bold, Black
- H2 (Subtitle): 28px, Regular, Dark Gray
```

### Content Containers
```
- Background: #FFFFFF or #F5F5F5
- Border: 1px solid #E0E0E0 (optional)
- Padding: 20px
- Margin: 10px
- Border-left: 4px solid #000000 (for emphasis blocks)
```

### CTA Buttons
```
- Background: #FF0000 (Primary) or #FFFFFF (Secondary)
- Text Color: #FFFFFF (Primary) or #FF0000 (Secondary)
- Font: 16px Bold, uppercase
- Padding: 12px 24px
- Border: None (Primary) or 2px solid #FF0000 (Secondary)
- Cursor: pointer
```

### Summary/Key Message Box
```
- Background: #000000
- Color: #FFFFFF
- Padding: 10px 30px
- Display: flex
- Gap: 20px
- Margin-top: 20px
- Label: 18px Bold, #FF0000
- Text: 20px Regular, #FFFFFF
```

### Timeline
```
- Left border: 2px solid #666666
- Items: 12px gap
- Bullets: 10px diameter, #FF0000
- Quarter label: 14px Bold, #FF0000
- Title: 20px Bold, #FFFFFF (on dark bg)
- Description: 14px Regular, #CCCCCC
```

### Charts (Chart.js)
```
- Container height: 200-300px
- Background: #FFFFFF
- Padding: 20px
- Bar color: #FF0000
- Grid color: #F0F0F0
- Font: Helvetica Neue, 12px
```

### Proof Points / Stats
```
- Value: 28px Bold, #FF0000
- Label: 14px Bold, uppercase, #000000
- Description: 12px Regular, #666666
- Background: #FFFFFF
- Border-left: 4px solid #000000
- Padding: 15px
```

---

## 5. LAYOUT PATTERNS

### Pattern 1: Title + Content (Single Column)
```
Header (60px top padding)
↓
Main content area (flex column)
↓
CTA or summary (bottom)
```

### Pattern 2: Two-Column Layout
```
Left Column (60% width)
├─ Content blocks
├─ Charts
└─ Text

Right Column (40% width)
├─ Timeline
├─ Stats
└─ Key info
```

### Pattern 3: Three-Column Grid
```
Column 1 (33%) | Column 2 (33%) | Column 3 (33%)
├─ Proof item  | ├─ Proof item  | ├─ Proof item
└─ Metric      | └─ Metric      | └─ Metric
```

---

## 6. RESPONSIVE & ALIGNMENT

### Vertical Alignment
- Headers: Top-aligned (60px padding)
- Content: Flex-based, centered where appropriate
- CTAs: Bottom-aligned (20px margin-top)

### Horizontal Alignment
- Text: Left-aligned (default)
- Headers: Left-aligned with red border
- CTAs: Center-aligned
- Grids: justify-evenly (fill horizontal space)

### No Overflow Rules
- **CRITICAL:** min-height: 720px (never height: 720px)
- **CRITICAL:** No padding-bottom on slide-container
- Use padding-top only for vertical spacing
- All containers must fit within 720px

---

## 7. VISUAL HIERARCHY

### Emphasis Order
1. **Highest:** Red (#FF0000) text, bold headlines
2. **High:** Black (#000000) text, large size
3. **Medium:** Dark Gray (#333333) text, regular size
4. **Low:** Light Gray (#F5F5F5) backgrounds, small text

### Contrast Rules
- Always 4.5:1 minimum contrast ratio
- Red on white: ✓ High contrast
- Dark gray on white: ✓ Good contrast
- Light gray on white: ✗ Avoid for text

---

## 8. HTML BASE TEMPLATE

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[SLIDE TITLE]</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js@3.9.1"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; }
        
        .slide-container {
            width: 1280px;
            min-height: 720px;
            background-color: #FFFFFF;
            position: relative;
            overflow: hidden;
            padding: 60px;
            padding-bottom: 41px;
            display: flex;
            flex-direction: column;
        }

        /* Header */
        .header {
            margin-bottom: 20px;
            border-left: 10px solid #FF0000;
            padding-left: 30px;
        }

        h1 {
            font-size: 56px;
            font-weight: 800;
            color: #000000;
            letter-spacing: -2px;
            line-height: 1;
        }

        h2 {
            font-size: 28px;
            font-weight: 300;
            color: #333333;
            margin-top: 5px;
        }

        h3 {
            font-size: 18px;
            font-weight: 700;
            color: #000000;
            margin-top: 10px;
        }

        /* Content */
        .content {
            flex: 1;
            display: flex;
            gap: 30px;
        }

        .content-block {
            background: #FFFFFF;
            padding: 20px;
            border: 1px solid #E0E0E0;
        }

        p {
            font-size: 16px;
            color: #333333;
            line-height: 1.4;
            margin-bottom: 10px;
        }

        /* CTA Button */
        .btn {
            background-color: #FF0000;
            color: #FFFFFF;
            font-size: 16px;
            font-weight: 700;
            padding: 12px 24px;
            border: none;
            cursor: pointer;
            text-transform: uppercase;
            margin-top: 10px;
        }

        .btn-secondary {
            background-color: #FFFFFF;
            color: #FF0000;
            border: 2px solid #FF0000;
        }

        /* Summary Box */
        .summary-box {
            background-color: #000000;
            color: #FFFFFF;
            padding: 10px 30px;
            margin-top: 20px;
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .summary-label {
            font-size: 18px;
            font-weight: 700;
            color: #FF0000;
            text-transform: uppercase;
            white-space: nowrap;
            border-right: 2px solid #333;
            padding-right: 20px;
        }

        .summary-text {
            font-size: 16px;
            font-weight: 400;
            line-height: 1.3;
        }

        /* Chart Container */
        .chart-section {
            flex: 1;
            background: #FFFFFF;
            padding: 20px;
            border: 1px solid #E0E0E0;
        }

        .section-title {
            font-size: 18px;
            font-weight: 700;
            color: #000000;
            margin-bottom: 10px;
            text-transform: uppercase;
            border-bottom: 2px solid #FF0000;
            display: inline-block;
            padding-bottom: 5px;
        }

    </style>
</head>
<body>
    <div class="slide-container">
        <div class="header">
            <h1>[SLIDE TITLE]</h1>
            <h2>[SUBTITLE]</h2>
        </div>

        <div class="content">
            <!-- Content goes here -->
        </div>

        <!-- Optional: Summary Box -->
        <div class="summary-box">
            <div class="summary-label">[LABEL]</div>
            <div class="summary-text">[MESSAGE]</div>
        </div>
    </div>
</body>
</html>
```

---

## 9. DESIGN CHECKLIST FOR EACH SLIDE

Before finalizing any slide, verify:

- [ ] Header with red left border (10px)
- [ ] Title: 56px Bold Black
- [ ] Subtitle: 28px Regular Dark Gray
- [ ] Body text: 16px Dark Gray
- [ ] All text readable (4.5:1 contrast minimum)
- [ ] Colors: Only Swiss Red, Black, Dark Gray, Light Gray, White
- [ ] No blue colors anywhere
- [ ] Spacing: 60px padding, 20px gaps
- [ ] No overflow (min-height: 720px)
- [ ] No padding-bottom on slide-container
- [ ] CTAs: Red background, white text, bold, uppercase
- [ ] Charts: Red bars, light gray grid
- [ ] Summary box: Black background, white text, red label
- [ ] Alignment: Left-aligned text, centered CTAs
- [ ] Font: Helvetica Neue throughout
- [ ] Line height: 1.0 for headers, 1.4 for body

---

## 10. QUICK REFERENCE

### Colors (Copy-Paste)
- Red: `#FF0000`
- Black: `#000000`
- Dark Gray: `#333333`
- Light Gray: `#F5F5F5`
- White: `#FFFFFF`
- Border Gray: `#E0E0E0`
- Chart Grid: `#F0F0F0`

### Font Sizes (Copy-Paste)
- Title: `56px` Bold
- Heading: `28px` Regular
- Subheading: `18px` Bold
- Body: `16px` Regular
- Small: `14px` Regular
- Label: `12px` Bold

### CSS Classes (Reusable)
- `.slide-container` - Main slide wrapper
- `.header` - Title section
- `.content` - Main content area
- `.content-block` - Content container
- `.btn` - Primary button
- `.btn-secondary` - Secondary button
- `.summary-box` - Key message box
- `.chart-section` - Chart container
- `.section-title` - Section heading

---

## LOCKED DESIGN

This design system is now locked. All future TEPA.swiss slides MUST follow this template exactly. No deviations without explicit approval.

**Last Updated:** December 10, 2025  
**Approved By:** Vikram  
**Status:** ACTIVE & BINDING

