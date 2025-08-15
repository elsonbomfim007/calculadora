# Folha de Campo – Coleta de Agentes Químicos (PWA leve)

App estático para coleta de dados de amostragem de agentes químicos, com base ACGIH (TLVs), cálculo de volume, registros locais e exportação CSV.

## 🚀 Como usar (GitHub Pages)
1. Crie um repositório no GitHub (ex.: `folha-campo`).
2. Faça upload destes arquivos (pasta `assets` incluída).
3. Vá em **Settings → Pages** e escolha **Deploy from a branch** (branch `main`, pasta `/root`).
4. Abra a URL do seu site (ex.: `https://SEU_USUARIO.github.io/folha-campo/`).

## 🧩 Como incorporar no Power Pages / Power Apps
- No Power Pages, crie uma página e adicione um **iFrame** apontando para a URL do GitHub Pages.
- Exemplo de iFrame:
  ```html
  <iframe src="https://SEU_USUARIO.github.io/folha-campo/" width="100%" height="900" style="border:0"></iframe>
  ```
- No Power Apps (Canvas), você pode abrir essa página com o comando:
  ```powerfx
  Launch("https://SEU_USUARIO.github.io/folha-campo/")
  ```

## 📦 Estrutura
```
/
├─ index.html                # Aplicação web
└─ assets/
   └─ banco_agentes_unificado.csv
```

## 📄 Licença (MIT)
Copyright (c) 2025
