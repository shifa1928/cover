# Ex.03 Book Front Cover Page Design
## Date: 2-12-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>The Little Book Nook</title>

    <style>

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Georgia, serif;
            background: linear-gradient(135deg, #211713, #594334, #9b8065);
            color: #f5e9d8;
            text-align: center;
        }

        header {
            padding: 25px;
            font-size: 36px;
            letter-spacing: 4px;
            color: #f5e9d8;
        }

        .container {
            width: 81%;
            margin: 45px auto;
            padding: 40px 35px;
            background: rgba(35, 23, 17, 0.75);
            border-radius: 25px;
        }

        .profile {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #d6b995;
            box-shadow: 0 5px 20px rgba(0,0,0,0.4);
        }

        h1 {
            font-size: 45px;
            color: #eac9a3;
            margin-top: 30px;
        }

        .intro {
            font-size: 20px;
            line-height: 1.8;
            margin-bottom: 40px;
        }

        .book {
            background-color: #ead9c2;
            color: #35251c;
            padding: 30px;
            border-radius: 18px;
            margin-top: 30px;
        }

        .book h2 {
            color: #503626;
            font-size: 30px;
        }

        .book h3 {
            font-size: 25px;
        }

        .book p {
            font-size: 19px;
            line-height: 1.7;
        }

        footer {
            padding: 25px;
            font-size: 18px;
            color: #f5e9d8;
        }

        @media (max-width: 600px) {
            header {
                font-size: 23px;
            }

            .container {
                width: 92%;
                padding: 25px 15px;
            }

            h1 {
                font-size: 32px;
            }

            .intro {
                font-size: 17px;
            }

            .book h2 {
                font-size: 23px;
            }
        }

    </style>
</head>

<body>

    <header>
        THE LITTLE BOOK NOOK
    </header>

    <div class="container">

        <!-- YOUR PHOTO -->
        <img src="myphoto.jpg" class="profile" alt="My Photo">

        <h1>Welcome to My World</h1>

        <p class="intro">
            A little corner filled with stories,
            dreams, imagination and endless possibilities.
        </p>

        <!-- BOOK SECTION -->
        <div class="book">

            <h2>✦ Book of the Month ✦</h2>

            <h3>The Starless Sea</h3>

            <p><b>By Erin Morgenstern</b></p>

            <p>
                A magical story of hidden worlds,
                mysterious libraries and unforgettable adventures.
            </p>

        </div>

    </div>

    <footer>
        "Between the pages, we find another world."
    </footer>

</body>
</html>
```

## OUTPUT:

![alt text](<WhatsApp Image 2026-12-02 at 20.39.53.jpeg>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
