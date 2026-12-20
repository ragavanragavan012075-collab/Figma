# Ex09 Event Registration Web Application
## Date:20-12-2026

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


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="div" >FULL NAME</div>
<div class="text-wrapper-2" >GENDER</div>
<div class="text-wrapper-3" >AGE</div>
<div class="text-wrapper-4" >REGISTERED NO</div>
<div class="text-wrapper-5" >MOBILE NUMBER</div>
<div class="text-wrapper-6" >EVENTS TO REGISTER</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-7" >REGISTER</div></div>
</body>
</html>

.android-compact {
  background-image: url(./img/android-compact-3.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .rectangle {
  position: absolute;
  top: 43px;
  left: 15px;
  width: 382px;
  height: 41px;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 50px;
  left: 35px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 139px;
  left: 15px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 238px;
  left: 15px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 340px;
  left: 15px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 438px;
  left: 18px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 545px;
  left: 18px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 651px;
  left: 18px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  position: absolute;
  top: 168px;
  left: 15px;
  width: 361px;
  height: 53px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-3 {
  position: absolute;
  top: 270px;
  left: 15px;
  width: 361px;
  height: 53px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-4 {
  position: absolute;
  top: 369px;
  left: 15px;
  width: 361px;
  height: 53px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-5 {
  position: absolute;
  top: 468px;
  left: 15px;
  width: 361px;
  height: 53px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-6 {
  position: absolute;
  top: 574px;
  left: 15px;
  width: 361px;
  height: 53px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-7 {
  position: absolute;
  top: 685px;
  left: 15px;
  width: 361px;
  height: 53px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-8 {
  position: absolute;
  top: 788px;
  left: 128px;
  width: 150px;
  height: 50px;
  background-color: #fff600;
}

.android-compact .text-wrapper-7 {
  position: absolute;
  top: 799px;
  left: 141px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="rectangle" ></div>
<p class="track-field" >Track &amp; Field (Individual &amp; Relays)<br/>Sprints: 100m, 200m, and 400m dashes<br/>Endurance: 800m, 1500m, or a short 3K/5K campus run<br/>Relays: 4×100m, 4×400m, and medley relays (great for department bragging rights)<br/>Jumps &amp; Throws: Long jump, triple jump, high jump, shot put, discus, and javelin<br/>Team Sports (Fast Formats)<br/>Cricket: 5-over or 6-over tennis-ball knockouts (plus a separate women&#39;s/mixed bracket)<br/>Football: 5-a-side or 7-a-side matches with shorter halves<br/>Basketball: 3×3 half-court tournament<br/>Volleyball : Best-of-three sets with rolling subs<br/>Kabaddi</p></div>
</body>
</html>
```

## OUTPUT:
![Uploading image.png…]()


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
