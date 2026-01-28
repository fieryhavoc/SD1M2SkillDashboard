# SD1M2SkillDashboard

STYLE.CSS Opdracht 1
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

DASHBOARD.HTML Opdracht 1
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

STYLE.CSS Opdracht 2
/* Google Font */
@import url('https://fonts.googleapis.com/css2?family=Arrancar&display=swap');
/*wil niet werken*/
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    font-size: 62.5%;
}

body {
    font-family: 'Arrancar', cursive;
    background-color: #f4f4f4;
    color: #333;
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
    padding: 2.5rem;
    border-radius: 0.8rem;
}

.card h2 {
    margin-bottom: 1.5rem;
    font-size: 2.4rem;
    text-align: center;
}

.contact-form {
    display: flex;
    flex-direction: column;
}

.form-group {
    display: flex;
    flex-direction: column;
    margin-bottom: 1.5rem;
}

label {
    margin-bottom: 0.5rem;
}

input,
textarea,
select {
    padding: 0.8rem;
    font-size: 1.4rem;
    border: 0.1rem solid #ccc;
    border-radius: 0.4rem;
}

.options {
    display: flex;
    gap: 1.5rem;
}

.checkbox label {
    flex-direction: row;
}

.btn-submit {
    margin-top: 1rem;
    background-color: #e67e22;
    color: #ffffff;
    padding: 1rem;
    font-size: 1.6rem;
    border: none;
    border-radius: 0.6rem;
    cursor: pointer;
}

.btn-submit:hover {
    background-color: #cf711f;
}

.footer {
    background-color: #a04444;
    color: #ffffff;
    text-align: center;
    padding: 1.5rem;
    font-size: 1.4rem;
}

DASHBOARD.HTML Opdracht 2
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

<main>
    <section class="dashboard">

        <section class="card">
            <h2>Blok 1</h2>
            <p>ASDJSAJASDHJASDA</p>
        </section>

        <section class="card">
            <h2>Blok 2</h2>
            <p>FHFFGNFNBGDSF</p>
        </section>

        <section class="card">
            <h2>Blok 3</h2>
            <p>YUKUKGHJHFFH</p>
        </section>

        <section class="card">
            <h2>Contactformulier</h2>

            <form action="#" method="post" class="contact-form">

                <div class="form-group">
                    <label for="naam">Naam</label>
                    <input type="text" id="naam" name="naam" required>
                </div>

                <div class="form-group">
                    <label for="email">E-mailadres</label>
                    <input type="email" id="email" name="email" required>
                </div>

                <div class="form-group">
                    <label for="bericht">Bericht</label>
                    <textarea id="bericht" name="bericht" rows="3" required></textarea>
                </div>

                <div class="form-group">
                    <label>Geslacht</label>
                    <div class="options">
                        <label><input type="radio" name="geslacht" value="man"> Man</label>
                        <label><input type="radio" name="geslacht" value="vrouw"> Vrouw</label>
                    </div>
                </div>

                <div class="form-group checkbox">
                    <label>
                        <input type="checkbox" name="nieuwsbrief">
                        Inschrijven voor het overnemen van de wereld
                    </label>
                </div>

                <div class="form-group">
                    <label for="onderwerp">Onderwerp</label>
                    <select id="onderwerp" name="onderwerp">
                        <option value="vraag">Vraag</option>
                        <option value="feedback">Feedback</option>
                        <option value="klacht">Klacht</option>
                    </select>
                </div>

                <button type="submit" class="btn-submit">Versturen</button>

            </form>
        </section>

    </section>
</main>

<footer class="footer">
    <p>&copy; 2026 Dashboard</p>
</footer>

</body>
</html>
