KnowledgeNest/
│
├── public/                    → Static frontend files (HTML, CSS, JS, images)
│   ├── style.css
│   ├── brain.png
│   ├── animal images...
│   ├── history images...
│
├── views/                     → EJS templates (backend-rendered pages)
│   ├── home.ejs
│   ├── topics.ejs
│   ├── animala.ejs
│   ├── history.ejs
│   ├── explore.ejs
│   ├── about.ejs
│   ├── contact.ejs
│   └── partials/
│        ├── header.ejs
│        ├── footer.ejs
│
├── models/                   
│   └── Fact.js                → MongoDB Schema (CRUD operations)
│
├── server.js                  → Main Express server
├── package.json               → npm scripts & dependencies
├── .env                       → MongoDB connection string (ignored by Git)
└── README.md                  → Project documentation
