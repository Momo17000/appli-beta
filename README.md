# appli-beta
imimport express from "express";
import cors from "cors";
import path from "path";
import { fileURLToPath } from "url";
import { createServer } from "http";
import { setupVite } from "./vite";
import { serveStatic } from "./static";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();
app.use(cors());
app.use(express.json());

/* =========================
   TYPES (LEBONCOIN-LIKE)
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
  createdAt: Date;
};

/* =========================
   DONNÉES EN MÉMOIRE
========================= */

let ITEMS: Item[] = [];
let ID = 1;

/* =========================
   SEED (EXEMPLES)
========================= */

ITEMS.push(
  {
    id: ID++,
    title: "iPhone 12",
    category: "multimedia",
    price: 450,
    imageUrl: "https://picsum.photos/400/300?1",
    createdAt: new Date("2024-02-10")
  },
  {
    id: ID++,
    title: "Vélo électrique",
    category: "loisirs",
    price: 1200,
    imageUrl: "https://picsum.photos/400/300?2",
    createdAt: new Date("2023-12-15")
  },
  {
    id: ID++,
    title: "Appartement T2",
    category: "immobilier",
    price: 950,
    imageUrl: "https://picsum.photos/400/300?3",
    createdAt: new Date("2024-01-05")
  }
);

/* =========================
   API
========================= */

/**
 * GET /api/items
 * Query params :
 * - category
 * - sort = price_asc | price_desc | date_asc | date_desc
 */
app.get("/api/items", (req, res) => {
  let result = [...ITEMS];
  const { category, sort } = req.query;

  if (category) {
    result = result.filter(i => i.category === category);
  }

  switch (sort) {
    case "price_asc":
      result.sort((a, b) => a.price - b.price);
      break;
    case "price_desc":
      result.sort((a, b) => b.price - a.price);
      break;
    case "date_asc":
      result.sort((a, b) => a.createdAt.getTime() - b.createdAt.getTime());
      break;
    case "date_desc":
      result.sort((a, b) => b.createdAt.getTime() - a.createdAt.getTime());
      break;
  }

  res.json(result);
});

/* =========================
   SERVER
========================= */

(async () => {
  const httpServer = createServer(app);

  if (app.get("env") === "development") {
    await setupVite(httpServer, app);
  } else {
    serveStatic(app);
  }

  // SPA fallback
  app.get(/^(?!\/api).*/, (_req, res) => {
    res.sendFile(path.resolve(__dirname, "..", "client", "index.html"));
  });

  httpServer.listen(5000, "0.0.0.0", () => {
    console.log("Server running on http://localhost:5000");
  });
})();
port express from "express";
import cors from "cors";
import path from "path";
import { fileURLToPath } from "url";
import { createServer } from "http";
import { setupVite } from "./vite";
import { serveStatic } from "./static";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();
app.use(cors());
app.use(express.json());

/* =========================
   DONNÉES EN MÉMOIRE
========================= */

type BienType =
  | "multimedia"
  | "maison"
  | "loisirs"
  | "vehicules"
  | "immobilier"
  | "services";

type Item = {
  id: number;
  title: string;
  category: BienType;
  price: number;
  imageUrl: string;
  createdAt: Date;
};

let ITEMS: Item[] = [];
let ID = 1;

/* =========================
   SEED (EXEMPLES)
========================= */

  items.push({
    id: ITEM_ID++,
    title: "Achat groupé : Tondeuse",
    description: "Pour le jardin partagé du quartier.",
    imageUrl: "https://res.cloudinary.com/dtzyhvnwr/image/upload/v1700000000/tondeuse.jpg",
    targetPrice: 50000,
    category: "Jardin",
    status: "open",
    winnerId: null,
    createdAt: new Date().toISOString()
  });

  {
    id: ID++,
    title: "iPhone 12",
    category: "multimedia",
    price: 450,
    imageUrl: "https://picsum.photos/400/300?2",
    createdAt: new Date("2024-02-10")
  },
  {
    id: ID++,
    title: "Vélo électrique",
    category: "loisirs",
    price: 1200,
    imageUrl: "https://picsum.photos/400/300?3",
    createdAt: new Date("2023-12-15")
  }
);

/* =========================
   API
========================= */

/**
 * GET /api/items
 * Query params :
 * - category
 * - sort=price_asc | price_desc | date_asc | date_desc
 */
app.get("/api/items", (req, res) => {
  let result = [...ITEMS];

  const { category, sort } = req.query;

  // Filtre catégorie
  if (category) {
    result = result.filter(i => i.category === category);
  }

  // Tri
  switch (sort) {
    case "price_asc":
      result.sort((a, b) => a.price - b.price);
      break;
    case "price_desc":
      result.sort((a, b) => b.price - a.price);
      break;
    case "date_asc":
      result.sort(
        (a, b) => a.createdAt.getTime() - b.createdAt.getTime()
      );
      break;
    case "date_desc":
      result.sort(
        (a, b) => b.createdAt.getTime() - a.createdAt.getTime()
      );
      break;
  }

  res.json(result);
});

/* =========================
   SERVER
========================= */

(async () => {
  const httpServer = createServer(app);

  if (app.get("env") === "development") {
    await setupVite(httpServer, app);
  } else {
    serveStatic(app);
  }

  app.get(/^(?!\/api).*/, (_req, res) => {
    res.sendFile(path.resolve(__dirname, "..", "client", "index.html"));
  });

  httpServer.listen(5000, "0.0.0.0", () => {
    console.log("Server running on http://localhost:5000");
  });
})();
