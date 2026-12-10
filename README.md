# Ex09 Event Registration Web Application
## Date: 09/12/2026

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
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Saveetha Book Store</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: #F5F5F5;
      font-family: Arial, Helvetica, sans-serif;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      gap: 40px;
      padding: 40px 20px;
      min-height: 100vh;
    }

    .frame {
      position: relative;
      width: 430px;
      height: 932px;
      flex-shrink: 0;
      overflow: hidden;
    }

    .abs { position: absolute; }

    /* Shared header */
    .college-logo {
      left: 7px;
      top: 59px;
      height: 60px;
    }

    .tnea {
      top: 59px;
      width: 103px;
      height: 58px;
      background: #1F4FB4;
      color: #fff;
      text-align: center;
      padding-top: 4px;
    }
    .tnea small { display: block; font-size: 12px; font-weight: 700; }
    .tnea b { display: block; font-size: 36px; line-height: 1.1; font-weight: 800; }

    /* Frame 3: Purple store screen */
    .purple { background: #C832E6; }

    .emblem {
      left: 85px;
      top: 210px;
      width: 260px;
      height: 260px;
      object-fit: contain;
    }

    .store-title {
      left: 85px;
      top: 692px;
      color: #fff;
      font-size: 48px;
      font-weight: 700;
      line-height: 1.1;
    }

    /* Frame 1: Orange book cover screen */
    .orange { background: #FF8C2A; }

    .cover-img {
      left: 30px;
      top: 197px;
      width: 373px;
      height: 540px;
      object-fit: cover;
    }

    .buy-btn {
      left: 132px;
      top: 765px;
      width: 165px;
      height: 61px;
      background: #FFC8D6;
      border: none;
      font-size: 15px;
      font-weight: 700;
      color: #000;
      cursor: pointer;
    }

    /* Frame 2: Yellow payment screen */
    .yellow { background: #FFCC00; }

    .panel {
      left: 34px;
      top: 195px;
      width: 360px;
      height: 525px;
      background: #D9D9D9;
    }

    .pay-btn {
      position: absolute;
      left: 22px;
      width: 311px;
      height: 47px;
      border: none;
      font-size: 18px;
      font-weight: 700;
      color: #000;
      cursor: pointer;
    }
    .pay-btn.payment { top: 47px;  background: #00C8D8; }
    .pay-btn.upi     { top: 114px; background: #00C9B8; }
    .pay-btn.netbank { top: 190px; background: #00C4F0; }
    .pay-btn.cod     { top: 262px; background: #0A84FF; }
  </style>
</head>
<body>

  <!-- Frame 3: Purple store screen -->
  <div class="frame purple">
    <img class="abs emblem" src="emblem.png" alt="Saveetha Engineering College emblem">
    <h1 class="abs store-title">SAVEETHA<br>BOOK<br>STORE</h1>
  </div>

  <!-- Frame 1: Orange book cover screen -->
  <div class="frame orange">
    <img class="abs college-logo" src="logo.png" alt="Saveetha Engineering College - Autonomous">
    <div class="abs tnea"><small>TNEA CODE</small><b>1216</b></div>

    <img class="abs cover-img" src="cover.png" alt="Web Development: The Complete Reference">

    <button class="abs buy-btn">CLICK HERE TO BUY</button>
  </div>

  <!-- Frame 2: Yellow payment screen -->
  <div class="frame yellow">
    <img class="abs college-logo" src="logo.png" alt="Saveetha Engineering College - Autonomous" style="left:12px;">
    <div class="abs tnea" style="left:310px;width:99px;"><small>TNEA CODE</small><b>1216</b></div>

    <div class="abs panel">
      <button class="pay-btn payment">PAYMENT OPTION</button>
      <button class="pay-btn upi">PAY UPI</button>
      <button class="pay-btn netbank">NETBANKING</button>
      <button class="pay-btn cod">CASH ON DELIVERY</button>
    </div>
  </div>

</body>
</html>
~~~

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot 2026-12-09 212741" src="https://github.com/user-attachments/assets/0e6adc90-dd2b-4a9a-a91f-a6584cf67e4b" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
