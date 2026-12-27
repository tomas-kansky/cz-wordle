# CZ Wordle

Česká verze hry Wordle — uhádni skryté slovo v omezeném počtu pokusů. Po každém pokusu hra označí písmena, která jsou na správném místě, která ve slově jsou, ale jinde, a která ve slově nejsou vůbec.

## Funkce

- Volba délky slova (4–6 písmen) na úvodní obrazovce
- Dynamické české slovníky podle zvolené délky slova
- Herní mřížka a klávesnice na obrazovce
- Systém hlášení slov

## Technologie

- React 19 + TypeScript
- Vite
- Tailwind CSS 4

## Spuštění lokálně

```bash
npm install
npm run dev
```

Další skripty:

```bash
npm run build    # produkční build (tsc + vite build)
npm run preview  # náhled produkčního buildu
npm run lint     # ESLint
```

## Autor

[Tomáš Kanský](https://tomas-kansky.cz/) · [GitHub](https://github.com/tomas-kansky)
