# Ex08 Event Registration Web Application
## Date:08.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event" ><img class="screenshot" src="img/screenshot-2026-12-03-141740-1.png" />
<div class="text-wrapper" >Username</div>
<div class="rectangle" ></div>
<div class="div" >Password</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-2" >Login</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-3" >Cancel</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
 -webkit-font-smoothing: antialiased;
 box-sizing: border-box;
}
html,
body {
 margin: 0px;
 min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
 outline: 2px solid #4a90e2 !important;
 outline: -webkit-focus-ring-color auto 5px !important;
}
a {
 text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCro
@font-face {
 font-family: "Inter-Regular";
 src: local("Inter-Regular");
}

style.css

event {
 background-color: #902929;
 width: 100%;
 min-width: 700px;
 min-height: 840px;
 position: relative;
}
.event .screenshot {
 position: absolute;
 top: 79px;
 left: 21px;
 width: 591px;
 height: 87px;
 aspect-ratio: 6.78;
 object-fit: cover;
}
.event .text-wrapper {
 position: absolute;
 top: 318px;
 left: 45px;
 font-family: "Inter-Regular", Helvetica;
 font-weight: 400;
 color: #ffffff;
 font-size: 36px;
 letter-spacing: 0;
 line-height: normal;
}
.event .rectangle {
 position: absolute;
 top: 318px;
 left: 352px;
 width: 228px;
 height: 57px;
 background-color: #d9d9d9;
}
.event .div {
 position: absolute;
 top: 539px;
 left: 45px;
 font-family: "Inter-Regular", Helvetica;
 font-weight: 400;
 color: #ffffff;
 font-size: 44px;
 letter-spacing: 0;
 line-height: normal

.event .rectangle-2 {
 position: absolute;
 top: 536px;
 left: 360px;
 width: 220px;
 height: 60px;
 background-color: #d9d9d9;
}
.event .rectangle-3 {
 position: absolute;
 top: 708px;
 left: 50px;
 width: 169px;
 height: 61px;
 background-color: #a8a62f;
}
.event .text-wrapper-2 {
 position: absolute;
 top: 722px;
 left: 89px;
 width: 148px;
 font-family: "Inter-Regular", Helvetica;
 font-weight: 400;
 color: #ffffff;
 font-size: 30px;
 letter-spacing: 0;
 line-height: normal;
}
.event .rectangle-4 {
 position: absolute;
 top: 727px;
 left: 439px;
 width: 209px;
 height: 47px;
 background-color: #cb31a0;
}
.event .text-wrapper-3 {
 position: absolute;
 top: 728px;
 left: 495px;
 font-family: "Inter-Regular", Helvetica;
 font-weight: 400;
 color: #ffffff;
 font-size: 30px;
 letter-spacing: 0;
 line-height: normal;
 white-space: nowrap;
}

```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot 2026-12-08 101805" src="https://github.com/user-attachments/assets/cc035b2c-5c39-498a-91b7-654dbc8019a4" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
