<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <title>School Zoekmachine</title>
  <style>
    body {
      font-family: Arial;
      text-align: center;
      margin-top: 100px;
      background: #f2f2f2;
    }

    input {
      width: 400px;
      padding: 12px;
      font-size: 18px;
    }

    button {
      padding: 12px 20px;
      font-size: 18px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h1>School Zoekmachine</h1>

  <input type="text" id="zoek" placeholder="Zoek iets voor school...">
  <button onclick="zoeken()">Zoeken</button>

  <script>
    function zoeken() {
      let query = document.getElementById("zoek").value;

      // Geblokkeerde woorden
      let verboden = [
        "spel", "game", "roblox", "minecraft",
        "fortnite", "crazygames", "poki"
      ];

      let klein = query.toLowerCase();

      for (let woord of verboden) {
        if (klein.includes(woord)) {
          alert("Deze zoekopdracht is niet toegestaan.");
          return;
        }
      }

      // Alleen educatieve websites
      let zoekUrl =
        "https://www.google.com/search?q=" +
        encodeURIComponent(query + " site:.edu OR site:schooltv.nl OR site:wikipedia.org");

      window.open(zoekUrl, "_blank");
    }
  </script>

</body>
</html>
