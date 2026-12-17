# Ex09 Event Registration Web Application
## Date:12/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
frame 1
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
<div class="android-compact" ><img class="sec-logo" src="img/sec-logo-01as-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="text-wrapper" >LOGIN</div>
<div class="text-wrapper-2" >REGISTER NOW</div></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}



style.css


.android-compact {
  background-image: url(./img/android-compact-1.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .sec-logo {
  position: absolute;
  top: 12px;
  left: 0;
  width: 412px;
  height: 83px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-compact .rectangle {
  top: 688px;
  left: 58px;
  background-color: #0087ff;
  position: absolute;
  width: 298px;
  height: 62px;
  box-shadow: 0px 4px 4px #00000040;
}

.android-compact .div {
  top: 785px;
  left: 57px;
  background-color: #ea2c2c;
  position: absolute;
  width: 298px;
  height: 62px;
  box-shadow: 0px 4px 4px #00000040;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 697px;
  left: 150px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 794px;
  left: 71px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}



frame 2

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
<div class="android-compact" ><img class="saveetha-engineering" src="img/saveetha-engineering-college-logo-1.png" />
<div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="text-wrapper-2" >AGE:</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-3" >NAME:</div>
<div class="text-wrapper-4" >GENDER:</div>
<div class="text-wrapper-5" >DEP:</div>
<div class="text-wrapper-6" >BEST AT:</div>
<div class="text-wrapper-7" >REGISTER</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}


style.css

.android-compact {
  background-image: url(./img/android-compact-2.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 407px;
  min-height: 917px;
  position: relative;
}

.android-compact .saveetha-engineering {
  position: absolute;
  top: 51px;
  left: 140px;
  width: 127px;
  height: 127px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 217px;
  left: 37px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #03ff57;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle {
  top: 285px;
  left: 43px;
  width: 161px;
  height: 53px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .div {
  top: 372px;
  left: 43px;
  width: 161px;
  height: 53px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 384px;
  left: 60px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  top: 459px;
  left: 43px;
  width: 161px;
  height: 53px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-3 {
  top: 551px;
  left: 47px;
  width: 161px;
  height: 53px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-4 {
  top: 638px;
  left: 43px;
  width: 161px;
  height: 53px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-5 {
  top: 824px;
  left: 38px;
  width: 340px;
  height: 62px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 297px;
  left: 60px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 473px;
  left: 47px;
  width: 106px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 560px;
  left: 60px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 652px;
  left: 60px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-7 {
  position: absolute;
  top: 841px;
  left: 145px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}



frame 3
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
<div class="android-compact" ><img class="saveetha-engineering" src="img/saveetha-engineering-college-logo-2.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >NO OF EVENTS;</div>
<div class="div" >FOOTBALL</div>
<div class="text-wrapper-2" >VOLLEY BALL</div>
<div class="text-wrapper-3" >KOKO</div>
<div class="text-wrapper-4" >TABLE TENNIS</div>
<div class="text-wrapper-5" >BADMINTON</div>
<div class="text-wrapper-6" >KABBADI</div></div>
</body>
</html>


globals.css


/* Global CSS */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html,
body {
    width: 100%;
    min-height: 100%;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    overflow-x: hidden;
}

img {
    display: block;
    max-width: 100%;
}

h1,
h2,
p {
    margin: 0;
}



style.css


/* Main Background */

.main-container {
    width: 100%;
    max-width: 420px;
    min-height: 100vh;
    margin: 0 auto;

    background-image: url("images/background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;

    position: relative;
    overflow: hidden;
    padding-top: 25px;
}

/* College Logo */

.logo-container {
    width: 60px;
    height: 60px;
    margin: 0 auto;
}

.logo-container img {
    width: 100%;
    height: 100%;
    object-fit: contain;
}

/* Events Main Container */

.events-container {
    width: 70%;
    margin: 40px auto 0;
}

/* Heading */

.events-heading {
    width: 100%;
    min-height: 36px;

    background-color: #ff5d67;

    display: flex;
    align-items: center;
    justify-content: center;
}

.events-heading h2 {
    color: #000000;
    font-size: 15px;
    font-weight: bold;
    text-align: center;
}

/* Events List */

.events-list {
    width: 100%;
    min-height: 241px;

    background-color: #ff5d67;

    padding: 8px 18px 20px;
}

.events-list p {
    color: #ffffff;
    font-size: 12px;
    font-weight: bold;

    margin-top: 16px;
    line-height: 1.3;
}

/* Responsive Design */

@media screen and (max-width: 300px) {

    .events-container {
        width: 75%;
    }

    .events-heading h2 {
        font-size: 13px;
    }

    .events-list {
        padding-left: 12px;
    }
}
```

## OUTPUT:
<img width="376" height="805" alt="Screenshot 2026-12-17 115331" src="https://github.com/user-attachments/assets/fd91bf1e-77b4-4de6-b6f8-0eb7a66ee333" />
<img width="395" height="815" alt="Screenshot 2026-12-17 115343" src="https://github.com/user-attachments/assets/f02db8f8-e445-4cba-be30-a4bf69ac3009" />
<img width="387" height="822" alt="Screenshot 2026-12-17 115356" src="https://github.com/user-attachments/assets/f72f3595-73bc-4e71-90a6-339a045bb414" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
