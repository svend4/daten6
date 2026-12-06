# Dynamic Catalog System with Versioning & Plugin Architecture

> A universal content management platform combining hierarchical organization, multi-dimensional versioning, and anchor-based plugin architecture for dynamic content presentation

![Status](https://img.shields.io/badge/status-design%20%26%20prototype-blue)
![Version](https://img.shields.io/badge/version-2.0-green)
![License](https://img.shields.io/badge/license-MIT-yellow)

---

## 1. Overview

**Dynamic Catalog System** is a comprehensive, production-ready platform for organizing, versioning, and presenting any hierarchical content with unlimited nesting depth. It uniquely combines three powerful concepts:

- **Mosaicked Interface**: Visual grid-based presentation with adaptive card layouts
- **Multi-Dimensional Versioning**: Automatic content evolution tracking across version and detail-level dimensions
- **Anchor-Based Plugins**: Flexible architecture supporting PHP, Python, Node.js, Ruby, and external APIs

The system excels at managing diverse use cases—from museum collections and restaurant menus to knowledge bases and product catalogs—while maintaining complete separation between static presentation structure and dynamic content.

### Key Differentiators

**Dual-Branch Architecture**: Project offers two implementation pathways:
- **Basic System** (`claude/dynamic-catalog-system-hweJv`) - Fast 4-5 week development for simple catalogs
- **Versioned System** (`claude/versioned-content-system-71e5`) ⭐ - Advanced multi-dimensional versioning with auto-transformations for encyclopedias and knowledge bases

**Holographic Principle**: Every hierarchy level exhibits the same visual structure but contains different content, enabling unlimited depth without layout complexity.

**Three Core Concepts**:
1. **Static Skeleton** - Unchanging HTML/CSS/API foundation
2. **Dynamic Content** - Easily updated elements, metadata, and media
3. **Mosaic Composition** - Cards arranged in adaptive grids, like photo tiles

---

## 2. Quick Start

### Run the Interactive Prototype

The working prototype demonstrates the full concept without backend requirements:

```bash
# Option 1: Direct file access
open prototype/index.html

# Option 2: Local server (recommended)
cd prototype
python3 -m http.server 8000
# Navigate to http://localhost:8000
```

### Explore the Demo

1. **Main View**: 8 root categories with mosaicked display
2. **Navigation**: Click any category to drill down through 4+ hierarchy levels
3. **Breadcrumb**: Use navigation crumbs to traverse up the hierarchy
4. **Search**: Filter items by name, description, or tags
5. **Detail Modal**: Click a final item to view complete information

### Console Commands

Open browser console (F12) and try:

```javascript
// View current application state
AppState

// Load a specific category
loadCatalog('stamps-france')

// Auto-navigate through several levels
demoNavigation()

// Find item by ID
getItemById('stamp-eiffel-1989')

// Build navigation breadcrumb
buildBreadcrumb('stamps-france')
```

---

## 3. Installation & Setup

### Project Structure

```
daten6/
├── docs/                              # Complete documentation
│   ├── ARCHITECTURE.md                # System design & principles
│   ├── TECHNICAL_SPECIFICATION.md     # Component specs & APIs
│   ├── VERSIONING_SYSTEM.md           # Multi-dimensional versioning
│   ├── PLUGIN_ANCHOR_SYSTEM.md        # Anchor & plugin patterns
│   ├── CHUNKING_METHODOLOGY_v1_0.md   # Content chunking strategies
│   ├── INTEGRATION_MAP_v1.0.0.md      # System integration points
│   └── APPENDIX_*.md                  # Extended documentation
│
├── prototype/                         # Working HTML/JS/CSS demo
│   ├── index.html                     # Static skeleton (HTML)
│   ├── styles.css                     # Styles and grid layout
│   ├── data.js                        # Test data structure
│   ├── app.js                         # Navigation & interaction logic
│   └── README.md                      # Prototype documentation
│
└── README.md                          # This file
```

### Environment Setup

**For Development (Prototype)**:
```bash
# No dependencies needed - open in browser
cd daten6/prototype
python3 -m http.server 8000
# Access at http://localhost:8000
```

**For Production Backend**:
```bash
# Node.js environment (recommended)
Node.js 20.x LTS
MongoDB 7.0+
Redis 7.0+ (optional, for caching)

# Install dependencies
npm install
npm run dev
```

**Supported Browsers**:
- Chrome 120+
- Firefox 120+
- Safari 17+
- Edge 120+
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## 4. Usage & Core Concepts

### Understanding the Architecture

**Two-Layer Design**:

```
┌────────────────────────────────────────┐
│  LAYER 1: STATIC SKELETON              │
│  ├─ HTML structure (unchanging)        │
│  ├─ CSS styles & grid system           │
│  ├─ JavaScript navigation logic        │
│  └─ Stable API endpoints               │
└────────────────────────────────────────┘
              ↓ Anchors ↓
┌────────────────────────────────────────┐
│  LAYER 2: DYNAMIC CONTENT              │
│  ├─ Widgets (PHP, Python, Node.js)     │
│  ├─ Catalog items & metadata           │
│  ├─ Images & multimedia                │
│  └─ External data sources              │
└────────────────────────────────────────┘
```

### Mosaicked Grid

Each category displays as an adaptive grid of cards:

```
┌──────────┬──────────┬──────────┬──────────┐
│  Card 1  │  Card 2  │  Card 3  │  Card 4  │
│ 📸  IMG  │ 📸  IMG  │ 📸  IMG  │ 📸  IMG  │
│ Title    │ Title    │ Title    │ Title    │
│ Desc...  │ Desc...  │ Desc...  │ Desc...  │
│ 12 items │ 8 items  │ 5 items  │ 1 item   │
└──────────┴──────────┴──────────┴──────────┘
```

Each card features:
- **Thumbnail image** with 4:3 aspect ratio
- **Title and brief description**
- **Tag display** (first 3 tags)
- **Child count indicator** (bottom-right badge)
- **Hover animations** for interactivity

### Hierarchical Navigation

Navigate unlimited depth with consistent interface:

```
Main Catalog
 ├─ Level 1 Categories (Stamps, Menus, Collections)
 │   ├─ Level 2 Subcategories (By Region, By Type)
 │   │   ├─ Level 3 Groups (European Stamps)
 │   │   │   ├─ Level 4 Countries (France)
 │   │   │   │   ├─ Level 5 Cities (Paris)
 │   │   │   │   │   └─ Level 6+ Individual Items
```

### Data Model

Standard element structure:

```javascript
{
  id: 'unique-identifier',
  title: 'Display Title',
  description: 'Detailed description of the item',
  icon: '🏛️',                          // Emoji or URL
  color: '#3498db',                    // Theme color (hex)
  tags: ['tag1', 'tag2', 'tag3'],      // Search tags
  type: 'category',                    // category|collection|item|widget|page
  thumbnail: 'https://...image.jpg',   // Preview image URL
  childrenCount: 25,                   // Count of nested items
  metadata: {                          // Custom fields
    year: 2024,
    author: 'Creator Name',
    source: 'Origin',
    customField: 'Any value'
  }
}
```

### Adding Content

**Add a New Item**:

Edit `prototype/data.js`:

```javascript
// Find parent category
MOCK_DATA['stamps-france'].push({
  id: 'stamp-arc-triomphe-1995',
  title: 'Arc de Triomphe, 1995',
  description: 'Monument to French military victories',
  icon: '🏛️',
  tags: ['paris', 'monument', '1995'],
  type: 'item',
  metadata: {
    year: 1995,
    country: 'France',
    denomination: '3.50 francs',
    rarity: 'Rare'
  }
});

// Update parent's children count
```

---

## 5. Architecture & System Design

### Presentation Layers

**Frontend Components**:
```
App Root
├── Provider Layer
│   ├── AuthContext (JWT authentication)
│   ├── ThemeContext (styling & theming)
│   └── CatalogContext (global state)
├── Router
│   ├── Public Routes
│   │   ├── HomePage (root catalog)
│   │   ├── CatalogPage (category view)
│   │   └── ItemDetail (full item display)
│   └── Protected Routes
│       ├── AdminDashboard (management)
│       └── EditorPanel (content editing)
└── Layouts
    ├── MainLayout (header, nav, footer)
    └── CatalogLayout (title, grid, breadcrumb)
```

### Backend Components

**API Architecture**:
- **Express.js/Fastify** server
- **MongoDB** document database
- **Redis** caching layer
- **WebSocket** real-time updates
- **JWT** authentication
- **Multer + Sharp** image processing

**Database Collections**:

```
catalog_items/          # Core content
├── _id: ObjectId
├── title, description
├── parentId, path, level (hierarchy)
├── thumbnail, images
├── tags, metadata
├── children[], childrenCount
├── isPublished
├── permissions (view, edit, delete)
└── timestamps

users/                  # Users & roles
├── email, username, passwordHash
├── role (guest|user|editor|admin)
├── profile (firstName, lastName, avatar)
└── timestamps

activity_log/           # Audit trail
├── action (create|update|delete|view)
├── entity, entityId
├── userId, changes
└── timestamp
```

### Technology Stack

**Frontend**:
- React 18+ or Vue 3+
- Vite build system
- TailwindCSS + CSS Modules
- React Router or Vue Router
- Zustand/Redux Toolkit state management

**Backend**:
- Node.js 20+ LTS
- Express.js or Fastify
- MongoDB 7+
- Redis 7+ (caching)
- JWT + Passport.js (auth)
- Multer + Sharp (image processing)
- Chokidar (file watching)

**Infrastructure**:
- Vercel/Netlify (frontend hosting)
- Railway/Render (backend)
- AWS S3/Cloudinary (image storage)
- CloudFlare CDN
- GitHub Actions (CI/CD)

---

## 6. Multi-Dimensional Versioning System

### Core Concept

Content evolves along **two independent axes simultaneously**:

**Vertical Axis (Depth)**: Detail level progression
- L0: Title (2-3 words)
- L1: Brief (1-2 sentences, ~50 chars)
- L2: Medium (3-6 sentences, ~200 chars)
- L3: Extended (7-20 sentences, ~500 chars)
- L4: Detailed (21-50 sentences, ~1500 chars)
- L5: Complete (51-100 sentences, ~3000 chars)
- L6+: Comprehensive (100+ sentences, full book)

**Horizontal Axis (Time)**: Version progression
- v1.0, v1.1, v1.2 (minor updates)
- v2.0, v2.1 (major structure changes)
- v3.0+ (significant expansions)

### Content Transformation Pipeline

**Principle**: "Nothing is ever deleted; information promotes upward"

```
v1.0: "Paris is France's capital."
      ↓
v2.0: Header: "Paris is France's capital."
      Description: "Paris is France's capital and largest city.
                    Population ~2.2M. Founded in 3rd century.
                    Famous for Eiffel Tower, Louvre, Notre-Dame."
      ↓
v3.0: Header-1: "Paris is France's capital."
      Header-2: "Paris is France's capital and largest city..."
      Description: "[20 detailed paragraphs covering history,
                     geography, culture, landmarks, cuisine...]"
```

### Versioning Schema

```javascript
{
  version: {
    major: 2,
    minor: 3,
    patch: 0,
    full: "v2.3.0"
  },
  
  moduleCode: "MOD-MENU-001",           // Category identifier
  
  hierarchy: {
    path: "1.2.3.4",                     // Nesting: root.sub.sub.item
    level: 3,
    parentPath: "1.2.3"
  },
  
  detailLevel: {
    code: "L3",                          // Current detail level
    characterCount: 487,
    sentenceCount: 8,
    wordCount: 72
  },
  
  revision: {
    code: "REV-2024-12-28-001",
    number: 1,
    timestamp: Date
  },
  
  content: {
    mainTitle: "Restaurant Menu",        // Immutable main title
    headers: [                           // Hierarchical headers
      { level: 1, text: "...", detailLevel: "L1" },
      { level: 2, text: "...", detailLevel: "L2" }
    ],
    description: "[Current detailed content]",
    descriptionHistory: [                // Archive of previous versions
      { text: "...", detailLevel: "L1", timestamp: Date }
    ]
  },
  
  transformations: [                    // Track all changes
    {
      type: "expansion",
      fromLevel: "L2",
      toLevel: "L3",
      timestamp: Date,
      triggeredBy: "admin_update"
    }
  ]
}
```

### Automatic Transformation Rules

**Rule 1: Content Expansion**
- When new content is 50%+ longer than current
- System creates new version
- Previous description becomes header
- Transformation recorded in history

**Rule 2: Header Promotion**
- When description length justifies it
- Previous description added to headers array
- Previous headers pushed up the hierarchy
- Original title remains immutable

**Rule 3: Detail Level Detection**
- Automatic calculation based on word count
- L0: ≤10 words, L1: ≤30, L2: ≤100, L3: ≤300, etc.
- Triggers version bumps when crossing thresholds

---

## 7. Anchor & Plugin System

### What Are Anchors?

**Anchors** are standardized connection points for embedding external content into the main catalog. Think of them like electrical outlets: a stable interface for plugging in diverse "appliances" (plugins).

```
Main Catalog (Static Skeleton)
    │ Anchor-001
    ├── PHP Restaurant Menu Widget
    │ Anchor-002
    ├── Python Photo Gallery
    │ Anchor-003
    ├── Node.js Product Catalog API
    │ Anchor-004
    └── External iframe Service
```

### Anchor Types

**1. API Anchor** (Recommended)
```javascript
{
  anchorId: "ANCHOR-MENU-001",
  type: "api",
  source: {
    url: "https://restaurant.com/api/menu",
    method: "GET",
    format: "json"
  },
  refresh: { mode: "auto", interval: 3600000 }  // 1 hour
}
```

**2. iframe Anchor** (Isolated)
```html
<div data-anchor-id="ANCHOR-IFRAME-001">
  <iframe src="https://external-service.com/widget" 
          sandbox="allow-scripts allow-same-origin">
  </iframe>
</div>
```

**3. Web Component Anchor** (Standard)
```html
<custom-menu-widget
  data-anchor-id="ANCHOR-WC-001"
  data-source="https://api.restaurant.com/menu">
</custom-menu-widget>
```

**4. Microfrontend Anchor** (Independent App)
```javascript
loadMicroApp({
  name: 'menu-widget',
  entry: 'https://menu.restaurant.com',
  container: '#anchor-menu-001'
});
```

### Multi-Language Support

**PHP Widget Example**:
```php
<?php
header('Content-Type: application/json');
header('Access-Control-Allow-Origin: *');

$db = new PDO('mysql:host=localhost;dbname=restaurant', 'user', 'pass');
$stmt = $db->query('SELECT * FROM menu_items WHERE active = 1');
$items = $stmt->fetchAll(PDO::FETCH_ASSOC);

echo json_encode(['success' => true, 'data' => ['items' => $items]]);
?>
```

**Python Flask Example**:
```python
from flask import Flask, jsonify
from flask_cors import CORS
import sqlite3

app = Flask(__name__)
CORS(app)

@app.route('/api/menu')
def get_menu():
    conn = sqlite3.connect('restaurant.db')
    cursor = conn.cursor()
    cursor.execute('SELECT * FROM menu_items WHERE active = 1')
    items = cursor.fetchall()
    
    return jsonify({
        'success': True,
        'data': {'items': [dict(item) for item in items]}
    })

if __name__ == '__main__':
    app.run(port=5000)
```

**Node.js Example**:
```javascript
const express = require('express');
const cors = require('cors');
const app = express();

app.use(cors());

app.get('/api/menu', async (req, res) => {
  const items = await db.query('SELECT * FROM menu_items');
  res.json({ success: true, data: { items } });
});

app.listen(3000);
```

### Auto-Refresh Mechanisms

**Polling (Interval-Based)**:
```javascript
class AnchorManager {
  startAutoRefresh(config) {
    setInterval(() => {
      this.refreshAnchor(config.anchorId);
    }, config.refresh.interval);
  }
}
```

**WebSocket (Real-Time)**:
```javascript
class WebSocketAnchor {
  connect() {
    this.ws = new WebSocket(this.config.source.url);
    this.ws.onmessage = (event) => {
      this.data = JSON.parse(event.data);
      this.render();
    };
  }
}
```

**Server-Sent Events (SSE)**:
```javascript
class SSEAnchor {
  connect() {
    this.eventSource = new EventSource(this.config.source.url);
    this.eventSource.onmessage = (event) => {
      this.data = JSON.parse(event.data);
      this.render();
    };
  }
}
```

---

## 8. Contributing & Development

### Getting Started

**1. Understand the Architecture**:
```bash
# Read in this order:
1. docs/ARCHITECTURE.md
2. docs/TECHNICAL_SPECIFICATION.md
3. docs/VERSIONING_SYSTEM.md
4. docs/PLUGIN_ANCHOR_SYSTEM.md
```

**2. Run the Prototype**:
```bash
cd prototype
python3 -m http.server 8000
# Open http://localhost:8000 in browser
```

**3. Modify Test Data**:
Edit `prototype/data.js` to add/modify items:
```javascript
MOCK_DATA['stamps-france'].push({
  id: 'new-stamp-id',
  title: 'New Stamp Title',
  // ... other properties
});
```

### Development Workflow

**Backend Setup**:
```bash
# Clone and install
git clone https://github.com/svend4/daten6.git
cd daten6
npm install

# Configure environment
cp .env.example .env
# Edit .env with your database credentials

# Start development server
npm run dev
```

**Frontend Development** (if using React):
```bash
cd frontend
npm install
npm run dev
# Access at http://localhost:5173
```

### Testing Strategy

**Unit Tests**:
```bash
npm run test
```

**E2E Tests**:
```bash
npm run test:e2e
```

**Performance Tests**:
```bash
npm run test:perf
```

### Pull Request Process

1. Fork the repository
2. Create feature branch: `git checkout -b feature/description`
3. Make changes following code style
4. Write/update tests
5. Commit with clear messages: `git commit -m "feat: description"`
6. Push to branch: `git push origin feature/description`
7. Create Pull Request with detailed description

### Code Style

- **JavaScript**: ESLint + Prettier
- **CSS**: PostCSS + Autoprefixer
- **Commits**: Conventional Commits format
- **Components**: Functional, with hooks

---

## 9. Troubleshooting & FAQ

### Common Issues

**Q: Prototype shows blank page**
- A: Check browser console (F12) for errors
- Ensure files (index.html, styles.css, data.js, app.js) are in same directory
- Try accessing via `python3 -m http.server 8000` instead of file://

**Q: Grid layout doesn't adapt on mobile**
- A: Check viewport meta tag in index.html
- Verify CSS media queries are loading
- Clear browser cache and reload

**Q: Search/filter not working**
- A: Check tags are set on items in data.js
- Verify search input is focused
- Check browser console for JavaScript errors

**Q: Why isn't my new item showing?**
- A: Verify item is in correct parent array in MOCK_DATA
- Check item has valid `id` property (must be unique)
- Ensure parent's `childrenCount` is updated

### Performance Optimization

**For Large Datasets**:
- Enable Redis caching: `cache.ttl = 1800000`
- Use virtual scrolling for 1000+ items
- Implement lazy loading for images
- Compress images to WebP format

**For Slow Networks**:
- Configure CDN with CloudFlare
- Enable gzip compression
- Minimize bundle size
- Use next-gen image formats

### Browser Compatibility

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Grid Layout | ✅ | ✅ | ✅ | ✅ |
| CSS Variables | ✅ | ✅ | ✅ | ✅ |
| Fetch API | ✅ | ✅ | ✅ | ✅ |
| WebSocket | ✅ | ✅ | ✅ | ✅ |
| Web Components | ✅ | ✅ | ⚠️ | ✅ |

---

## 10. Roadmap & Support

### Development Phases

**Phase 0: Planning** ✅ Complete
- Architecture documentation
- Technical specification
- Working prototype with 50+ test items
- Comprehensive use case analysis

**Phase 1: Backend API** (2 weeks) → In Progress
- Express/Fastify server setup
- MongoDB schema implementation
- REST API endpoints (catalog CRUD)
- JWT authentication system
- File upload & image processing

**Phase 2: React Frontend** (2 weeks)
- Component library implementation
- Grid and navigation components
- State management with Zustand/Redux
- Responsive design for all devices

**Phase 3: Admin Panel** (1 week)
- Content management interface
- Drag-and-drop item organization
- Batch upload functionality
- User role management

**Phase 4: Advanced Features** (1-2 weeks)
- WebSocket real-time updates
- File watcher for auto-import
- Virtual scrolling for large lists
- PWA support

**Phase 5: Testing & Hardening** (1 week)
- Unit test suite (Jest)
- End-to-end tests (Cypress/Playwright)
- Performance profiling
- Security audit

**Phase 6: Deployment** (1 week)
- Docker containerization
- CI/CD pipeline setup (GitHub Actions)
- Production deployment
- Monitoring and alerting

### Support & Community

**Documentation**:
- Architecture guide: `docs/ARCHITECTURE.md`
- API reference: `docs/TECHNICAL_SPECIFICATION.md`
- Database schema: `docs/DATABASE_SCHEMA.md`
- Implementation plan: `docs/IMPLEMENTATION_PLAN.md`

**Code Examples**:
- Working prototype in `prototype/`
- Component examples in React documentation
- API usage examples in technical spec

**Getting Help**:
1. Check the comprehensive documentation in `/docs/`
2. Review inline code comments and examples
3. Inspect the working prototype for patterns
4. File issues with detailed reproduction steps

### Version History

| Version | Date | Highlights |
|---------|------|-----------|
| v2.0 | Dec 2024 | Multi-dimensional versioning, anchors, plugin system |
| v1.5 | Nov 2024 | Advanced versioning concepts |
| v1.0 | Oct 2024 | Basic dynamic catalog with mosaic interface |

### License

MIT License - Free for personal, educational, and commercial use.

### Acknowledgments

Designed to demonstrate advanced concepts in content management:
- **Holographic Principle**: Self-similar structure at all levels
- **Separation of Concerns**: Static skeleton vs. dynamic content
- **Modular Architecture**: Plugins and anchors for extensibility
- **Multi-Dimensional Versioning**: Content evolution tracking

Built for teams managing complex, hierarchical information systems where flexibility, scalability, and content evolution matter.

---

**Version**: 2.0  
**Status**: Design, Prototype & Technical Documentation Phase  
**Last Updated**: December 2024  

🚀 **Ready to explore dynamic content management! Start with the prototype, then dive into the comprehensive documentation.**
