<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <style>
        div{
            height: 100vh;
            width: 100%;
            background-color: lightblue;
        }

        /* @media (max-width: 479px) */
        /* @media (min-width: 479px) */

        /* samsung A55 */
        @media(min-width: 320px) and (max-width: 360px)
        {
            div{
                background-color: red;
            }
        }
        @media (min-width: 360px) and (max-width: 412px)
        {
            div{
                background-color: black;
            }
        }
    </style>
    <title>Document</title>
</head>
<body>
    <div></div>
</body>
</html>






































<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        .parent{
            height: 200px;
            width: 50%;
            background-color: orange;
        }
        /* desktop */
        @media (min-width: 950px){
            .parent{
                background-color: yellow;
            }
            h1{
                font-size: 100px;
            }
        }
        /* mobile */
        @media (min-width: 320px) and (max-width: 479px){
            .parent{
                background-color: pink;
            }
            h1{
                font-size: 20px;
            }
        }

    </style>
</head>
<body>
    <h1>My Responsive Design</h1>
    <div class="parent"></div>
</body>
</html>