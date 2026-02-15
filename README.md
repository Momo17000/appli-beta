import express from "express";
import cors from "cors";
import path from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();
app.use(cors());
app.use(express.json());

/* =========================
   TYPES (style Leboncoin)
========================= */

type Category =
  | "multimedia"
  | "maison"
  | "loisirs"
  | "vehicules"
  | "immobilier"
  | "services";

type Item = {
  id: number;
  title: string;
  category: Category;
  price: number;
  imageUrl: string;
  createdAt: string;
};

/* =========================
   DONNÉES EN MÉMOIRE
========================= */

let ITEMS: Item[] = [];
let ID = 1;

/* =========================
   SEED (exemples)
========================= */

ITEMS.push(
  {
    id: ID++,
    title: "iPhone 12",
    category: "multimedia",
    price: 450,
    imageUrl: "https://picsum.photos/400/300?1",
    createdAt: new Date("2024-02-10").toISOString(),
  },
  {
    id: ID++,
    title: "Vélo électrique",
    category: "loisirs",
    price: 1200,
    imageUrl: "https://picsum.photos/400/300?2",
    createdAt: new Date("2023-12-15").toISOString(),
  },
  {
    id: ID++,
    title: "Appartement T2",
    category: "immobilier",
    price: 950,
    imageUrl: "https://picsum.photos/400/300?3",
    createdAt: new Date("2024-01-05").toISOString(),
  }
);

/* =========================
   API
========================= */

/**
 * GET /api/items
 * Query params:
 *  - category
 *  - sort = price_asc | price_desc | date_asc | date_desc
 */
app.get("/api/items", (req, res) => {
  let result = [...ITEMS];
  const { category, sort } = req.query;

  if (category) {
    result = result.filter((i) => i.category === category);
  }

  switch (sort) {
    case "price_asc":
      result.sort((a, b) => a.price - b.price);
      break;
    case "price_desc":
      result.sort((a, b) => b.price - a.price);
      break;
    case "date_asc":
      result.sort(
        (a, b) =>
          new Date(a.createdAt).getTime() -
          new Date(b.createdAt).getTime()
      );
      break;
    case "date_desc":
      result.sort(
        (a, b) =>
          new Date(b.createdAt).getTime() -
          new Date(a.createdAt).getTime()
      );
      break;
  }

  res.json(result);
});

/* =========================
   STATIC (Vercel / SPA)
========================= */

app.use(express.static(path.join(__dirname, "../client/dist")));

app.get("*", (_req, res) => {
  res.sendFile(path.join(__dirname, "../client/dist/index.html"));
});

/* =========================
   START
========================= */

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
