# aviator-backend
server.js
const express = require('express');
const puppeteer = require('puppeteer');
const cors = require('cors');

const app = express();
app.use(cors());

let historico = [];

function salvar(valor) {
  historico.push({
    valor: parseFloat(valor),
    time: Date.now()
  });

  historico = historico.filter(x =>
    Date.now() - x.time < 86400000
  );
}

async function iniciarScraper() {
  const browser = await puppeteer.launch({
    headless: true,
    args: ['--no-sandbox', '--disable-setuid-sandbox']
  });

  const page = await browser.newPage();

  await page.goto('https://vera.bet.br/games/banana/aviator-vera');

  await new Promise(r => setTimeout(r, 15000));

  setInterval(async () => {
    try {
      const valor = await page.evaluate(() => {
        const el = document.querySelector('.multiplier');
        return el ? el.innerText.replace('x','') : null;
      });

      if (valor) {
        console.log("Multiplicador:", valor);
        salvar(valor);
      }

    } catch (e) {}
  }, 2000);
}

iniciarScraper();

app.get('/dados', (req, res) => {
  res.json(historico);
});


{
  "name": "aviator-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "puppeteer": "^21.0.0"
  }
}
app.listen(3000, () => console.log("Servidor rodando"));
