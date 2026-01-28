# SD1M2SkillDashboard

STYLE.CSS
/* Google Font: Arrancar */
@import url('https://fonts.googleapis.com/css2?family=Arrancar&display=swap');
/*de font wil niet werken*/
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* 1rem = 10px */
html {
    font-size: 62.5%;
}

body {
    font-family: 'Arrancar', cursive;
    background-color: #f4f4f4;
    color: #a04444;
    font-size: 1.6rem;
    line-height: 1.6;
}

.header {
    background-color: #a04444;
    color: #ffffff;
    padding: 2rem;
    text-align: center;
}

.header h1 {
    font-size: 3.6rem;
}

/* Dashboard (Flexbox) */
.dashboard {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    padding: 2rem;
}

.card {
    flex: 0 0 calc(50% - 2rem);
    background-color: #ffffff;
    border: 0.2rem solid #cccccc;
    padding: 3rem;
    text-align: center;
    font-size: 1.8rem;
    border-radius: 0.8rem;
}

.footer {
    background-color: #a04444;
    color: #ffffff;
    text-align: center;
    padding: 1.5rem;
    font-size: 1.4rem;
}

DASHBOARD.HTML
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <h1>Mijn Dashboard</h1>
    </header>

    <main class="dashboard">
        <section class="card">Blok 1</section>
        <section class="card">Blok 2</section>
        <section class="card">Blok 3</section>
        <section class="card">Blok 4</section>
    </main>

    <footer class="footer">
        <p>&copy; 2026 Dashboard</p>
    </footer>

</body>
</html>
