# Ex.07 Restaurant Website
## Date: 19/12/2026
# Reference Number : 26012923

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
home.html 

<html>
<head>
    <title>My Restaurant Website</title>

    <link rel="stylesheet" href="home.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <div class="whatever">
        <h1>RIYORA</h1>
        <h2>THE ART OF EXQUISITE DINING</h2>
        <p class="quote">"Crafted with passion, Served with Elegance"</p>
        <p class="intro">Savour the Moment , Celebrate the Taste</p>
    <div class="photos">
        <img src="rest 1.jpeg" alt="Restaurant interior">
        <img src="rest 2.jpeg" alt="Restaurant courtyard">
        </div>

    </div>

    
    <footer>
        &copy;Ritha Priya A G (26012923)
    </footer>

</body>
</html>


home.css

body 
{
    margin: 0;
    background-image: url(download\ \(10\).jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family:"Times New Roman";
    color: rgb(245, 243, 219);
}

header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}


.whatever 
{
    padding: 30px;
}


h1 
{
    font-size: 70px;
    color: #f5d98e;
    margin: 0;
    font-weight: bold;
}


h2 
{
    font-size: 38px;
    margin-top: 0;
    margin-bottom: 20px;
}


.quote 
{
    text-align: center;
    font-size: 24px;
    font-style: italic;
    margin-top: 20px;
}


.intro 
{
    text-align: center;
    font-size: 22px;
    margin: 30px;
}


.photos 
{
    display: flex;
    justify-content: center;
    gap: 100px;
}

.photos img 
{
    width: 45%;
    height: 300px;
    border: 4px solid rgba(255, 245, 224, 0.82);
    border-radius: 18px;
}


footer 
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}


menu.html

<html>
<head>
    <title>Menu</title>

    <link rel="stylesheet" href="menu.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
        <h1>MENU</h1>
            <div class="cards">
                <div class="card"><img src="Loaded fries.jpg.jpeg" alt="Loaded Truffle Fries"><h3>Loaded Truffle Fries</h3><p>Rs. 290</p></div>
                <div class="card"><img src="Fried Calamari (Tender, Crunchy, Ready in 30 Minutes) - Will Cook For Smiles.jpg.jpeg" alt="Crispy Calamari"><h3>Crispy Calamari</h3><p>Rs. 500</p></div>
                <div class="card"><img src="3-Ingredient BBQ Country-Style Ribs.jpg.jpeg" alt="BBQ Ribs"><h3>BBQ Ribs</h3><p>Rs. 550</p></div>
                <div class="card"><img src="Korean-Style Shrimp Burger.jpg.jpeg" alt="Cheeseburger"><h3>Cheeseburger</h3><p>Rs. 520</p></div>
                <div class="card"><img src="Rustic Margherita Pizza _ Simple Italian Dinner.jpg.jpeg" alt="Margherita"><h3>Margherita</h3><p>Rs. 370</p></div>
                <div class="card"><img src="creamy mushroom.jpeg" alt="Creamy Mushroom"><h3>Creamy Mushroom</h3><p>Rs. 410</p></div>
                <div class="card"><img src="salmon with butter.jpeg" alt="Salmon with Butter"><h3>Salmon with Butter</h3><p>Rs. 650</p></div>
                <div class="card"><img src="brownie.jpeg" alt="Warm brownie"><h3>Warm brownie</h3><p>Rs. 400</p></div>
            </div>
    <footer>
        &copy;Ritha Priya A G (26012923)
    </footer>

</body>
</html>

menu.css

body 
{
    margin: 0;
    background-image: url(download\ \(10\).jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}
h1
{
  color: #f4ca83;
  font-size: 70px;
  margin: 22px 0 10px;
}
.cards {
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
 
}
.card {
  background: rgba(255, 248, 232, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border-radius: 16px;
  text-align: center;
}
.card img
{
 width: 100%;
 height:160px;

}
footer 
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}

admin.html

<html>
<head>
    <title>Admin</title>

    <link rel="stylesheet" href="admin.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>ADMINISTRATION TEAM</h1>
      <div class="cards">
        <div class="card person"><img src="ritha.jpeg" alt="RITHA PRIYA"><h3>Ritha Priya A G</h3><p>CEO</p></div>
        <div class="card person"><img src="thirissa.jpeg" alt="THIRISSA"><h3>Thirissa</h3><p>Customer Service Manager</p></div>
        <div class="card person"><img src="vijay.jpg" alt="VIJAY"><h3>vijay</h3><p>Marketing Manager</p></div>
        <div class="card person"><img src="Taehyung.jpg" alt="TAEHYUNG"><h3>TAEHYUNG</h3><p>Operations Manager</p></div>
        <div class="card person"><img src="Jungkook.jpg" alt="JUNGKOOK"><h3>Jungkook</h3><p>HR Manager</p></div>
        <div class="card person"><img src="JADDU.jpg" alt="JADEJA"><h3>Jadeja</h3><p>Executive Chef</p></div>
      </div>
      <footer>
        &copy;Ritha Priya A G (26012923)
    </footer>

</body>
</html>




admin.css

body 
{
    margin: 0;
    background-image: url(download\ \(10\).jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}
h1
{
  color: #f4ca83;
  font-size: 70px;
  margin: 22px 0 10px;
}
.cards {
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
 
}
.card {
  background: rgba(255, 248, 232, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border-radius: 16px;
  text-align: center;
}
.card img
{
 width: 100%;
 height:260px;
}
footer 
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}


contact.html

<html>
    <head>
        <title>Contact</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

        <h1>CONTACT</h1>
        <div class="contact-info">
            <h3>Visit us at:</h3>
            <p>Riyora,<br>08, Crown Avenue,<br> Mayfair,<br>India.</p>
            <h3>Phone:</h3>
            <p>+91 68080 23168</p>
            <h3>Email ID:</h3>
            <p>riyora8@gmail.com</p>
        </div>
        <footer>
            &copy;Ritha Priya A G (26012923)
        </footer>

    </body>
</html>

contact.css

body
{
    margin: 0;
    background-image: url(download\ \(10\).jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}
header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;
    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}

.contact-info 
{
  
  margin: auto;
  padding: 28px 36px;
  border-radius: 18px;
 
}
h1
{
  color: #f4ca83;
  font-size: 70px;
  margin: 22px 0 10px;
}
.contact-info h3 
{
  color: #f4ca83;
  font-size: 25px;
  margin: 22px 0 10px;
}
.contact-info p 
{
    color:antiquewhite;
    font-size: 18px;
    line-height: 1.55;
}
footer 
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}

```

## OUTPUT:
![alt text](<Screenshot 2026-12-19 001502.png>)
![alt text](<Screenshot 2026-12-19 001013.png>)
![alt text](<Screenshot 2026-12-19 001107.png>)
![alt text](<Screenshot 2026-12-19 000944.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
