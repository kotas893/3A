[nevim.html](https://github.com/user-attachments/files/23519114/nevim.html)
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>Moje koníčky</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header>
    <h1>Moje koníčky</h1>
    <nav>
        <ul>
            <li><a href="sport.html">Sport</a></li>
            <li><a href="hudba.html">Hudba</a></li>
            <li><a href="cestovani.html">Cestování</a></li>
            <li><a href="fotografovani.html">Fotografování</a></li>
        </ul>
    </nav>
</header>

<main>
    <h2>Vítejte na mém webu!</h2>
    <p>Vítám vás na stránkách, které jsou věnovány mým oblíbeným koníčkům. Každý z nich má v mém životě své místo a přináší mi radost i relaxaci. V následujících sekcích se s vámi podělím o své zkušenosti, zážitky i doporučení. Doufám, že se při čtení inspirujete k vyzkoušení něčeho nového.</p>
    <p>Najdete zde informace o sportu, hudbě, cestování i fotografování. Každá stránka obsahuje fotografie, odkazy a videa, které dané téma rozšiřují. Tento web vznikl jako školní projekt, ale může posloužit i jako malá osobní vizitka. Pokud vás něco zaujme, budu rád, když mi napíšete!</p>

    <img src="img/hobby.jpg" alt="Moje koníčky" width="500">

    <h3>Pododkazy</h3>
    <ul>
        <li><a href="sport.html#behani">Běhání</a></li>
        <li><a href="hudba.html#kytara">Hra na kytaru</a></li>
        <li><a href="cestovani.html#evropa">Cesty po Evropě</a></li>
    </ul>

    <iframe width="560" height="315" src="https://www.youtube.com/embed/zpOULjyy-n8?rel=0" title="Video"></iframe>
</main>

<footer>
    <p>&copy; 2025 Moje koníčky | <a href="https://www.wikipedia.org/">Wikipedia</a></p>
</footer>
</body>
</html>

<!-- ============================ -->
<!-- SPORT.HTML -->
<!-- ============================ -->

<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>Sport - Moje koníčky</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header>
    <h1>Sport</h1>
    <nav>
        <a href="index.html">Domů</a> | 
        <a href="hudba.html">Hudba</a> | 
        <a href="cestovani.html">Cestování</a> | 
        <a href="fotografovani.html">Fotografování</a>
    </nav>
</header>

<main>
    <h2>Proč miluji sport</h2>
    <p>Sport pro mě znamená nejen fyzickou aktivitu, ale i mentální relax. Každý trénink mi pomáhá odreagovat se od každodenního stresu a zlepšovat se. Rád zkouším nové sporty a sleduji své pokroky. Sport mi přináší radost, energii a nové přátele, se kterými sdílím stejnou vášeň.</p>
    <p>Nejvíce se věnuji běhání, cyklistice a zimním sportům, hlavně lyžování. Každý z těchto sportů má svá specifika, ale všechny mají společné jedno – svobodu pohybu. Níže najdete tři oblasti, kterým se věnuji nejčastěji.</p>

    <h3 id="behani">Běhání</h3>
    <p>Běhání mě naučilo vytrvalosti a disciplíně. Každé ráno vyrážím na trať kolem řeky a sleduji, jak se mění krajina s ročními obdobími.</p>

    <h3 id="cyklistika">Cyklistika</h3>
    <p>Na kole objevuji nové trasy a přírodní krásy. Mám rád silniční i horskou cyklistiku, podle nálady a počasí.</p>

    <h3 id="lyzovani">Lyžování</h3>
    <p>Zimní dovolené trávím na horách. Miluji pocit rychlosti a čerstvého horského vzduchu při sjezdu po čerstvém prašanu.</p>

    <ul>
        <li><a href="https://cs.wikipedia.org/wiki/Eliud_Kipchoge">Eliud Kipchoge</a></li>
        <li><a href="https://www.strava.com/">Strava</a></li>
        <li><a href="https://www.youtube.com/watch?v=ZyhrYis509A">Motivační video</a></li>
    </ul>
</main>

<footer>
    <p>&copy; 2025 Moje koníčky</p>
</footer>
</body>
</html>

<!-- ============================ -->
<!-- STYLE.CSS -->
<!-- ============================ -->

<style>
body {
    font-family: Arial, sans-serif;
    background-color: #f7f7f7;
    margin: 0;
    padding: 0;
}

header {
    background-color: #004080;
    color: white;
    padding: 20px;
    text-align: center;
}

nav ul {
    list-style-type: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin-right: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

main {
    padding: 20px;
    background-color: white;
    margin: 20px;
    border-radius: 10px;
}

h1, h2, h3 {
    color: #004080;
}

footer {
    text-align: center;
    padding: 10px;
    background-color: #004080;
    color: white;
}
</style>
