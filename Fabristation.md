# ThreadCraft Studio — Technical System Specification

**Version:** 1.0.0
**Stack:** TanStack Start · Bun · Convex · TypeScript · Shadcn/ui · Clerk Auth
**Document Type:** System Card / Technical Handoff Specification

---

## 1. System Overview

### 1.1 Product Summary

ThreadCraft Studio is a full-stack apparel customization platform enabling customers to design, proof, price, and order custom-printed garments. The system supports multiple print methods (DTG, screen print, DTF, sublimation, embroidery), provides a browser-based design studio with layered canvas editing, and includes production management tooling for fulfillment operations.

### 1.2 Core User Personas

| Persona | Description | Primary Goals |
|---------|-------------|---------------|
| **Retail Customer** | Individual ordering 1–24 pieces | Quick design, accurate preview, transparent pricing |
| **Team Organizer** | Coach, event planner, club admin | Roster upload, size collection, group checkout |
| **B2B Buyer** | Corporate/nonprofit purchaser | Quote requests, PO/invoicing, tax-exempt handling |
| **Creator/Reseller** | Artist selling designs on-demand | Storefront, royalty tracking, marketing assets |
| **Production Operator** | Internal print shop staff | Job tickets, routing, QC workflows |
| **Admin** | Platform owner | Analytics, inventory, content moderation |

### 1.3 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                               │
│  TanStack Start (SSR + SPA) · Shadcn/ui · Fabric.js/WebGL Canvas        │
└─────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           AUTH & IDENTITY                               │
│                         Clerk (JWT sessions)                            │
└─────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                            API / FUNCTIONS                              │
│              Convex (realtime DB + serverless functions)                │
│         ┌──────────────┬──────────────┬──────────────────────┐          │
│         │   Mutations  │   Queries    │   Actions (async)    │          │
│         └──────────────┴──────────────┴──────────────────────┘          │
└─────────────────────────────────────────────────────────────────────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│   File Storage      │  │  External Services  │  │   Background Jobs   │
│ Convex file storage │  │ Stripe · Shippo     │  │ PDF gen · AI · RIP  │
│ + CDN (R2/S3)       │  │ Clerk · Algolia     │  │ export pipelines    │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
```

---

## 2. Technology Stack Specification

### 2.1 Runtime & Tooling

| Layer | Technology | Purpose |
|-------|------------|---------|
| Runtime | **Bun 1.x** | JS/TS runtime, package manager, bundler |
| Framework | **TanStack Start** | Full-stack React framework (SSR, routing, loaders) |
| Database | **Convex** | Realtime document DB with integrated serverless functions |
| UI Components | **Shadcn/ui** | Accessible, composable Radix-based components |
| Auth | **Clerk** | User management, JWT sessions, org/team support |
| Language | **TypeScript 5.x** | Strict mode enabled throughout |

### 2.2 Key Libraries & Services

| Domain | Library/Service | Notes |
|--------|-----------------|-------|
| Canvas Engine | Fabric.js (primary) or Pixi.js (perf fallback) | WebGL acceleration preferred |
| PDF Generation | pdf-lib + sharp | Server-side via Convex actions |
| Image Processing | sharp, Jimp (serverless) | Resize, format conversion, background removal |
| AI Services | OpenAI / Replicate / Stability | Prompt-to-graphic, vectorization, upscaling |
| Payments | Stripe (Checkout, Invoicing, Connect) | Creator payouts via Connect |
| Shipping | Shippo or EasyPost | Multi-carrier rate shopping |
| Search | Convex full-text or Algolia | Product and asset search |
| Email | Resend or Postmark | Transactional (proofs, order updates) |
| Storage | Convex file storage + Cloudflare R2 | Versioned assets, CDN delivery |

### 2.3 Project Structure

```
/
├── app/
│   ├── routes/                 # TanStack Start file-based routes
│   │   ├── index.tsx
│   │   ├── products/
│   │   ├── studio/
│   │   ├── checkout/
│   │   ├── orders/
│   │   ├── admin/
│   │   └── api/                # Edge API routes if needed
│   ├── components/
│   │   ├── ui/                 # Shadcn primitives
│   │   ├── studio/             # Canvas, toolbars, panels
│   │   ├── product/            # Catalog, variants, size matrix
│   │   ├── checkout/           # Cart, payment, shipping
│   │   └── admin/              # Production ops, analytics
│   ├── hooks/
│   ├── lib/
│   │   ├── canvas/             # Fabric.js abstraction layer
│   │   ├── pricing/            # Client-side price preview logic
│   │   └── utils/
│   └── styles/
├── convex/
│   ├── schema.ts               # Convex schema definitions
│   ├── functions/
│   │   ├── products.ts
│   │   ├── designs.ts
│   │   ├── orders.ts
│   │   ├── pricing.ts
│   │   ├── users.ts
│   │   ├── assets.ts
│   │   ├── proofs.ts
│   │   ├── production.ts
│   │   └── ai.ts
│   └── _generated/
├── public/
│   ├── fonts/
│   └── mockups/
├── scripts/                    # Seed data, migrations
├── package.json
├── convex.json
├── tsconfig.json
└── bunfig.toml
```

---

## 3. Data Model (Convex Schema)

### 3.1 Core Entities

```typescript
// convex/schema.ts

import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // ─────────────────────────────────────────────────────────────
  // USERS & ORGANIZATIONS
  // ─────────────────────────────────────────────────────────────
  users: defineTable({
    clerkId: v.string(),
    email: v.string(),
    name: v.optional(v.string()),
    role: v.union(
      v.literal("customer"),
      v.literal("creator"),
      v.literal("operator"),
      v.literal("admin")
    ),
    organizationId: v.optional(v.id("organizations")),
    brandKit: v.optional(v.id("brandKits")),
    taxExempt: v.boolean(),
    taxCertificateUrl: v.optional(v.string()),
    createdAt: v.number(),
  })
    .index("by_clerk", ["clerkId"])
    .index("by_email", ["email"]),

  organizations: defineTable({
    name: v.string(),
    slug: v.string(),
    ownerId: v.id("users"),
    members: v.array(
      v.object({
        userId: v.id("users"),
        role: v.union(
          v.literal("designer"),
          v.literal("approver"),
          v.literal("purchaser"),
          v.literal("viewer")
        ),
      })
    ),
    brandKit: v.optional(v.id("brandKits")),
    createdAt: v.number(),
  }).index("by_slug", ["slug"]),

  brandKits: defineTable({
    ownerId: v.union(v.id("users"), v.id("organizations")),
    logos: v.array(v.id("assets")),
    colors: v.array(
      v.object({
        name: v.string(),
        hex: v.string(),
        pantone: v.optional(v.string()),
      })
    ),
    fonts: v.array(
      v.object({
        name: v.string(),
        url: v.string(),
        category: v.string(),
      })
    ),
    layouts: v.array(v.id("designTemplates")),
  }),

  // ─────────────────────────────────────────────────────────────
  // PRODUCT CATALOG
  // ─────────────────────────────────────────────────────────────
  productTypes: defineTable({
    name: v.string(), // "T-Shirt", "Hoodie", "Polo"
    slug: v.string(),
    subTypes: v.array(v.string()), // ["short-sleeve", "long-sleeve", ...]
    placements: v.array(
      v.object({
        id: v.string(), // "front", "back", "left-sleeve", etc.
        label: v.string(),
        printAreaWidth: v.number(), // inches
        printAreaHeight: v.number(),
        offsetX: v.number(),
        offsetY: v.number(),
      })
    ),
    active: v.boolean(),
  }).index("by_slug", ["slug"]),

  products: defineTable({
    sku: v.string(),
    productTypeId: v.id("productTypes"),
    brand: v.string(), // "Bella+Canvas", "Gildan", etc.
    styleName: v.string(), // "3001 Unisex Jersey Tee"
    subType: v.string(), // "short-sleeve"
    fabric: v.object({
      composition: v.string(), // "100% Airlume combed cotton"
      weight: v.number(), // GSM
      features: v.array(v.string()), // ["ring-spun", "pre-shrunk"]
    }),
    fit: v.union(
      v.literal("unisex"),
      v.literal("mens"),
      v.literal("womens"),
      v.literal("youth"),
      v.literal("relaxed"),
      v.literal("athletic")
    ),
    baseCost: v.number(), // wholesale cost
    retailPrice: v.number(),
    active: v.boolean(),
  })
    .index("by_sku", ["sku"])
    .index("by_type", ["productTypeId"]),

  productVariants: defineTable({
    productId: v.id("products"),
    color: v.object({
      name: v.string(), // "Heather Navy"
      hex: v.string(),
      category: v.union(
        v.literal("solid"),
        v.literal("heather"),
        v.literal("tie-dye"),
        v.literal("garment-dyed"),
        v.literal("mineral-wash")
      ),
      isDark: v.boolean(), // determines underbase requirements
    }),
    sizes: v.array(
      v.object({
        size: v.string(), // "XS", "S", "M", ..., "5XL"
        stock: v.number(),
        costAdjustment: v.number(), // +$2 for 2XL+
      })
    ),
    printMethods: v.array(
      v.union(
        v.literal("dtg"),
        v.literal("screen"),
        v.literal("dtf"),
        v.literal("sublimation"),
        v.literal("embroidery")
      )
    ),
    images: v.object({
      front: v.string(),
      back: v.string(),
      lifestyle: v.optional(v.string()),
    }),
    active: v.boolean(),
  })
    .index("by_product", ["productId"])
    .index("by_color", ["color.name"]),

  sizeGuides: defineTable({
    productId: v.id("products"),
    measurements: v.array(
      v.object({
        size: v.string(),
        chest: v.number(), // inches
        length: v.number(),
        sleeve: v.optional(v.number()),
        tolerance: v.number(),
      })
    ),
    fitNotes: v.string(),
  }),

  // ─────────────────────────────────────────────────────────────
  // DESIGN STUDIO
  // ─────────────────────────────────────────────────────────────
  assets: defineTable({
    ownerId: v.id("users"),
    organizationId: v.optional(v.id("organizations")),
    type: v.union(
      v.literal("upload"),
      v.literal("stock"),
      v.literal("ai-generated")
    ),
    fileType: v.union(
      v.literal("png"),
      v.literal("jpg"),
      v.literal("svg"),
      v.literal("pdf"),
      v.literal("psd"),
      v.literal("ai")
    ),
    storageId: v.id("_storage"),
    url: v.string(),
    thumbnailUrl: v.optional(v.string()),
    originalFilename: v.string(),
    width: v.optional(v.number()), // pixels
    height: v.optional(v.number()),
    dpi: v.optional(v.number()),
    colorSpace: v.optional(v.union(v.literal("rgb"), v.literal("cmyk"))),
    hasTransparency: v.boolean(),
    vectorData: v.optional(v.string()), // serialized SVG for true vectors
    license: v.union(
      v.literal("owned"),
      v.literal("royalty-free"),
      v.literal("editorial"),
      v.literal("unknown")
    ),
    tags: v.array(v.string()),
    createdAt: v.number(),
  })
    .index("by_owner", ["ownerId"])
    .index("by_org", ["organizationId"])
    .index("by_type", ["type"]),

  designs: defineTable({
    ownerId: v.id("users"),
    organizationId: v.optional(v.id("organizations")),
    name: v.string(),
    productId: v.id("products"),
    variantId: v.id("productVariants"),
    printMethod: v.union(
      v.literal("dtg"),
      v.literal("screen"),
      v.literal("dtf"),
      v.literal("sublimation"),
      v.literal("embroidery")
    ),
    placements: v.array(
      v.object({
        placementId: v.string(), // "front", "back", etc.
        enabled: v.boolean(),
        canvasState: v.string(), // serialized Fabric.js JSON
        dimensions: v.object({
          width: v.number(),
          height: v.number(),
        }),
        printSettings: v.object({
          // DTG-specific
          whiteUnderbase: v.optional(v.boolean()),
          // Screen-specific
          colorCount: v.optional(v.number()),
          halftone: v.optional(
            v.object({
              enabled: v.boolean(),
              lpi: v.number(),
              angle: v.number(),
            })
          ),
          pantones: v.optional(
            v.array(
              v.object({
                name: v.string(),
                code: v.string(),
              })
            )
          ),
          // Embroidery-specific
          stitchCount: v.optional(v.number()),
          threadColors: v.optional(v.array(v.string())),
        }),
      })
    ),
    qualityChecks: v.object({
      dpiPass: v.boolean(),
      minLineWidthPass: v.boolean(),
      colorCountPass: v.boolean(),
      contrastPass: v.boolean(),
      bleedPass: v.boolean(),
      warnings: v.array(v.string()),
    }),
    status: v.union(
      v.literal("draft"),
      v.literal("pending-approval"),
      v.literal("approved"),
      v.literal("rejected")
    ),
    version: v.number(),
    parentVersion: v.optional(v.id("designs")),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_owner", ["ownerId"])
    .index("by_org", ["organizationId"])
    .index("by_status", ["status"]),

  designTemplates: defineTable({
    name: v.string(),
    category: v.union(
      v.literal("sports"),
      v.literal("event"),
      v.literal("band"),
      v.literal("corporate"),
      v.literal("custom")
    ),
    productTypeId: v.id("productTypes"),
    placements: v.array(
      v.object({
        placementId: v.string(),
        canvasState: v.string(),
      })
    ),
    isPublic: v.boolean(),
    ownerId: v.optional(v.id("users")),
    createdAt: v.number(),
  }).index("by_category", ["category"]),

  // ─────────────────────────────────────────────────────────────
  // PROOFS & APPROVALS
  // ─────────────────────────────────────────────────────────────
  proofs: defineTable({
    designId: v.id("designs"),
    orderId: v.optional(v.id("orders")),
    version: v.number(),
    pdfUrl: v.string(),
    thumbnails: v.array(
      v.object({
        placementId: v.string(),
        url: v.string(),
      })
    ),
    metadata: v.object({
      dimensions: v.array(
        v.object({
          placementId: v.string(),
          width: v.string(),
          height: v.string(),
        })
      ),
      pantones: v.array(v.string()),
      stitchCount: v.optional(v.number()),
      inkCoverage: v.optional(v.number()), // percentage
    }),
    status: v.union(
      v.literal("pending"),
      v.literal("approved"),
      v.literal("rejected"),
      v.literal("revision-requested")
    ),
    approvalSignature: v.optional(
      v.object({
        signedBy: v.string(),
        signedAt: v.number(),
        ipAddress: v.string(),
      })
    ),
    comments: v.array(
      v.object({
        authorId: v.id("users"),
        text: v.string(),
        pinX: v.optional(v.number()),
        pinY: v.optional(v.number()),
        placementId: v.optional(v.string()),
        createdAt: v.number(),
      })
    ),
    createdAt: v.number(),
  })
    .index("by_design", ["designId"])
    .index("by_order", ["orderId"]),

  // ─────────────────────────────────────────────────────────────
  // ORDERS & CHECKOUT
  // ─────────────────────────────────────────────────────────────
  carts: defineTable({
    userId: v.optional(v.id("users")),
    sessionId: v.optional(v.string()), // guest cart
    items: v.array(
      v.object({
        designId: v.id("designs"),
        variantId: v.id("productVariants"),
        quantities: v.array(
          v.object({
            size: v.string(),
            qty: v.number(),
          })
        ),
        personalization: v.optional(
          v.array(
            v.object({
              size: v.string(),
              index: v.number(),
              name: v.optional(v.string()),
              number: v.optional(v.string()),
            })
          )
        ),
        unitPrice: v.number(),
        subtotal: v.number(),
      })
    ),
    totals: v.object({
      subtotal: v.number(),
      setupFees: v.number(),
      shipping: v.number(),
      tax: v.number(),
      total: v.number(),
    }),
    updatedAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_session", ["sessionId"]),

  orders: defineTable({
    orderNumber: v.string(), // "TC-20251206-XXXX"
    userId: v.id("users"),
    organizationId: v.optional(v.id("organizations")),
    items: v.array(
      v.object({
        designId: v.id("designs"),
        proofId: v.id("proofs"),
        productId: v.id("products"),
        variantId: v.id("productVariants"),
        printMethod: v.string(),
        quantities: v.array(
          v.object({
            size: v.string(),
            qty: v.number(),
          })
        ),
        personalization: v.optional(v.array(v.any())),
        unitPrice: v.number(),
        subtotal: v.number(),
      })
    ),
    pricing: v.object({
      subtotal: v.number(),
      setupFees: v.number(),
      rushFee: v.number(),
      discount: v.number(),
      shipping: v.number(),
      tax: v.number(),
      total: v.number(),
    }),
    payment: v.object({
      method: v.union(
        v.literal("card"),
        v.literal("ach"),
        v.literal("invoice"),
        v.literal("deposit")
      ),
      stripePaymentIntentId: v.optional(v.string()),
      stripeInvoiceId: v.optional(v.string()),
      depositAmount: v.optional(v.number()),
      balanceDue: v.optional(v.number()),
      paidAt: v.optional(v.number()),
    }),
    shipping: v.object({
      address: v.object({
        name: v.string(),
        company: v.optional(v.string()),
        line1: v.string(),
        line2: v.optional(v.string()),
        city: v.string(),
        state: v.string(),
        postalCode: v.string(),
        country: v.string(),
      }),
      method: v.string(),
      carrier: v.string(),
      estimatedDelivery: v.optional(v.string()),
      trackingNumber: v.optional(v.string()),
      trackingUrl: v.optional(v.string()),
      shippedAt: v.optional(v.number()),
    }),
    status: v.union(
      v.literal("pending-payment"),
      v.literal("pending-approval"),
      v.literal("approved"),
      v.literal("in-production"),
      v.literal("quality-check"),
      v.literal("shipped"),
      v.literal("delivered"),
      v.literal("cancelled"),
      v.literal("refunded")
    ),
    productionStatus: v.optional(
      v.object({
        stage: v.string(),
        assignedTo: v.optional(v.string()),
        startedAt: v.optional(v.number()),
        completedAt: v.optional(v.number()),
      })
    ),
    notes: v.optional(v.string()),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_org", ["organizationId"])
    .index("by_status", ["status"])
    .index("by_number", ["orderNumber"]),

  // ─────────────────────────────────────────────────────────────
  // PRODUCTION OPS
  // ─────────────────────────────────────────────────────────────
  jobTickets: defineTable({
    orderId: v.id("orders"),
    orderItemIndex: v.number(),
    ticketNumber: v.string(),
    barcode: v.string(),
    printMethod: v.string(),
    placements: v.array(
      v.object({
        placementId: v.string(),
        artFileUrl: v.string(), // print-ready file
        separationsUrl: v.optional(v.string()),
        dimensions: v.object({
          width: v.number(),
          height: v.number(),
        }),
        inks: v.optional(v.array(v.string())),
        threads: v.optional(v.array(v.string())),
      })
    ),
    quantities: v.array(
      v.object({
        size: v.string(),
        qty: v.number(),
      })
    ),
    station: v.union(
      v.literal("art-prep"),
      v.literal("screen-room"),
      v.literal("dtg-queue"),
      v.literal("dtf-queue"),
      v.literal("embroidery-queue"),
      v.literal("press"),
      v.literal("finishing"),
      v.literal("qc"),
      v.literal("packing"),
      v.literal("complete")
    ),
    assignedOperator: v.optional(v.string()),
    machineId: v.optional(v.string()),
    startedAt: v.optional(v.number()),
    completedAt: v.optional(v.number()),
    qcStatus: v.optional(
      v.object({
        passed: v.boolean(),
        defects: v.array(v.string()),
        photos: v.array(v.string()),
        inspectedBy: v.string(),
        inspectedAt: v.number(),
      })
    ),
    createdAt: v.number(),
  })
    .index("by_order", ["orderId"])
    .index("by_station", ["station"])
    .index("by_barcode", ["barcode"]),

  // ─────────────────────────────────────────────────────────────
  // CREATOR STOREFRONTS
  // ─────────────────────────────────────────────────────────────
  storefronts: defineTable({
    ownerId: v.id("users"),
    slug: v.string(),
    name: v.string(),
    description: v.optional(v.string()),
    logoUrl: v.optional(v.string()),
    bannerUrl: v.optional(v.string()),
    theme: v.object({
      primaryColor: v.string(),
      accentColor: v.string(),
    }),
    stripeConnectAccountId: v.optional(v.string()),
    royaltyPercentage: v.number(), // creator's cut
    active: v.boolean(),
    createdAt: v.number(),
  })
    .index("by_owner", ["ownerId"])
    .index("by_slug", ["slug"]),

  storefrontProducts: defineTable({
    storefrontId: v.id("storefronts"),
    designId: v.id("designs"),
    title: v.string(),
    description: v.optional(v.string()),
    basePrice: v.number(),
    markup: v.number(),
    availableVariants: v.array(v.id("productVariants")),
    campaignMode: v.optional(
      v.object({
        enabled: v.boolean(),
        goal: v.number(),
        currentCount: v.number(),
        endsAt: v.number(),
      })
    ),
    active: v.boolean(),
    createdAt: v.number(),
  })
    .index("by_storefront", ["storefrontId"])
    .index("by_design", ["designId"]),

  // ─────────────────────────────────────────────────────────────
  // ANALYTICS & AUDIT
  // ─────────────────────────────────────────────────────────────
  analyticsEvents: defineTable({
    eventType: v.string(),
    userId: v.optional(v.id("users")),
    sessionId: v.optional(v.string()),
    data: v.any(),
    createdAt: v.number(),
  }).index("by_type", ["eventType"]),
});
```

---

## 4. API Specification (Convex Functions)

### 4.1 Function Naming Convention

```
{domain}:{action}
```

| Domain | Examples |
|--------|----------|
| products | `products:list`, `products:getVariants`, `products:checkStock` |
| designs | `designs:create`, `designs:update`, `designs:duplicate`, `designs:getVersions` |
| assets | `assets:upload`, `assets:removeBackground`, `assets:vectorize` |
| pricing | `pricing:calculate`, `pricing:getBreaks` |
| proofs | `proofs:generate`, `proofs:approve`, `proofs:requestRevision` |
| orders | `orders:create`, `orders:updateStatus`, `orders:getTracking` |
| production | `production:createTicket`, `production:updateStation`, `production:logQC` |
| ai | `ai:generateGraphic`, `ai:suggestColorways`, `ai:upscale` |

### 4.2 Key Function Signatures

```typescript
// ─────────────────────────────────────────────────────────────
// PRODUCTS
// ─────────────────────────────────────────────────────────────

// Query: Get paginated product catalog
products:list({
  productTypeSlug?: string;
  fit?: Fit;
  fabricFeatures?: string[];
  printMethod?: PrintMethod;
  cursor?: string;
  limit?: number;
}) => {
  products: Product[];
  nextCursor?: string;
}

// Query: Get variants with availability matrix
products:getVariants({
  productId: Id<"products">;
}) => {
  variants: ProductVariant[];
  availabilityMatrix: {
    [colorName: string]: {
      [size: string]: {
        stock: number;
        printMethods: PrintMethod[];
      };
    };
  };
}

// Query: Real-time stock check
products:checkStock({
  variantId: Id<"productVariants">;
  quantities: { size: string; qty: number }[];
}) => {
  available: boolean;
  shortages: { size: string; requested: number; available: number }[];
  alternatives?: Id<"productVariants">[];
}

// ─────────────────────────────────────────────────────────────
// DESIGNS
// ─────────────────────────────────────────────────────────────

// Mutation: Create new design
designs:create({
  productId: Id<"products">;
  variantId: Id<"productVariants">;
  printMethod: PrintMethod;
  name?: string;
}) => Id<"designs">

// Mutation: Save canvas state (debounced autosave)
designs:updatePlacement({
  designId: Id<"designs">;
  placementId: string;
  canvasState: string; // Fabric.js JSON
  dimensions: { width: number; height: number };
}) => void

// Mutation: Run quality checks
designs:validateQuality({
  designId: Id<"designs">;
}) => {
  dpiPass: boolean;
  minLineWidthPass: boolean;
  colorCountPass: boolean;
  contrastPass: boolean;
  bleedPass: boolean;
  warnings: string[];
}

// Mutation: Duplicate design with new variant
designs:duplicate({
  designId: Id<"designs">;
  targetVariantId?: Id<"productVariants">;
  name?: string;
}) => Id<"designs">

// Query: Get version history
designs:getVersions({
  designId: Id<"designs">;
}) => {
  versions: {
    id: Id<"designs">;
    version: number;
    thumbnail: string;
    updatedAt: number;
  }[];
}

// ─────────────────────────────────────────────────────────────
// ASSETS
// ─────────────────────────────────────────────────────────────

// Mutation: Generate upload URL
assets:getUploadUrl({
  filename: string;
  contentType: string;
}) => {
  uploadUrl: string;
  storageId: Id<"_storage">;
}

// Mutation: Process uploaded file
assets:processUpload({
  storageId: Id<"_storage">;
  filename: string;
}) => {
  assetId: Id<"assets">;
  url: string;
  thumbnailUrl: string;
  width: number;
  height: number;
  dpi: number;
  hasTransparency: boolean;
}

// Action: Remove background (async)
assets:removeBackground({
  assetId: Id<"assets">;
  threshold?: number;
  feather?: number;
}) => {
  newAssetId: Id<"assets">;
  url: string;
}

// Action: Vectorize raster image (async)
assets:vectorize({
  assetId: Id<"assets">;
  colors?: number;
  smoothing?: number;
}) => {
  newAssetId: Id<"assets">;
  svgUrl: string;
}

// ─────────────────────────────────────────────────────────────
// PRICING
// ─────────────────────────────────────────────────────────────

// Query: Calculate full price breakdown
pricing:calculate({
  designId: Id<"designs">;
  quantities: { size: string; qty: number }[];
  rush?: boolean;
}) => {
  lineItems: {
    description: string;
    unitPrice: number;
    quantity: number;
    subtotal: number;
  }[];
  garmentCost: number;
  printCost: number;
  setupFees: number;
  rushFee: number;
  subtotal: number;
  perUnit: number;
  quantityBreaks: {
    minQty: number;
    perUnit: number;
    savings: number;
  }[];
  estimatedTurnaround: {
    min: number; // business days
    max: number;
  };
}

// ─────────────────────────────────────────────────────────────
// PROOFS
// ─────────────────────────────────────────────────────────────

// Action: Generate proof PDF (async)
proofs:generate({
  designId: Id<"designs">;
}) => {
  proofId: Id<"proofs">;
  pdfUrl: string;
  thumbnails: { placementId: string; url: string }[];
}

// Mutation: Approve proof with signature
proofs:approve({
  proofId: Id<"proofs">;
  signature: string; // typed name
}) => void

// Mutation: Request revision with comments
proofs:requestRevision({
  proofId: Id<"proofs">;
  comments: {
    text: string;
    pinX?: number;
    pinY?: number;
    placementId?: string;
  }[];
}) => void

// ─────────────────────────────────────────────────────────────
// ORDERS
// ─────────────────────────────────────────────────────────────

// Mutation: Create order from cart
orders:createFromCart({
  cartId: Id<"carts">;
  shippingAddress: Address;
  shippingMethod: string;
  paymentMethod: PaymentMethod;
  notes?: string;
}) => {
  orderId: Id<"orders">;
  orderNumber: string;
  stripeClientSecret?: string; // for card payments
}

// Mutation: Process webhook payment confirmation
orders:confirmPayment({
  stripePaymentIntentId: string;
}) => void

// Query: Get order with tracking
orders:getWithTracking({
  orderId: Id<"orders">;
}) => {
  order: Order;
  timeline: {
    status: string;
    timestamp: number;
    description: string;
  }[];
}

// ─────────────────────────────────────────────────────────────
// AI FEATURES
// ─────────────────────────────────────────────────────────────

// Action: Generate graphic from prompt
ai:generateGraphic({
  prompt: string;
  style?: "vector" | "vintage" | "minimalist" | "illustrative";
  colorPalette?: string[]; // hex colors
  printMethod: PrintMethod; // constraints for color count
}) => {
  assetId: Id<"assets">;
  url: string;
  thumbnailUrl: string;
}

// Action: Suggest colorways for design
ai:suggestColorways({
  designId: Id<"designs">;
  count?: number;
}) => {
  suggestions: {
    variantId: Id<"productVariants">;
    colorName: string;
    adjustedInkColors: string[];
    contrastScore: number;
  }[];
}

// Action: AI upscale low-res image
ai:upscale({
  assetId: Id<"assets">;
  targetDpi: number;
}) => {
  newAssetId: Id<"assets">;
  url: string;
  newDpi: number;
}
```

---

## 5. Design Studio Specification

### 5.1 Canvas Architecture

```typescript
interface CanvasConfig {
  engine: "fabric" | "pixi";
  width: number; // viewport pixels
  height: number;
  zoom: number;
  panOffset: { x: number; y: number };
  gridEnabled: boolean;
  gridSize: number; // pixels
  snapToGrid: boolean;
  snapToCenter: boolean;
  rulersEnabled: boolean;
  safeAreaVisible: boolean;
  bleedVisible: boolean;
}

interface PrintArea {
  placementId: string;
  label: string;
  widthInches: number;
  heightInches: number;
  dpi: number; // working resolution (typically 300)
  safeMarginInches: number;
  bleedInches: number;
}

interface CanvasObject {
  id: string;
  type: "image" | "text" | "shape" | "path" | "group";
  assetId?: Id<"assets">;
  locked: boolean;
  visible: boolean;
  opacity: number;
  blendMode: BlendMode;
  // Position & transform
  left: number;
  top: number;
  width: number;
  height: number;
  scaleX: number;
  scaleY: number;
  angle: number;
  flipX: boolean;
  flipY: boolean;
  // Type-specific properties
  src?: string; // image
  text?: string; // text
  fontFamily?: string;
  fontSize?: number;
  fill?: string | Gradient | Pattern;
  stroke?: string;
  strokeWidth?: number;
  // etc.
}

interface LayerState {
  objects: CanvasObject[];
  selectedIds: string[];
  clipboard?: CanvasObject[];
  history: {
    past: CanvasObject[][];
    future: CanvasObject[][];
  };
}
```

### 5.2 Tool Definitions

| Tool | Keyboard | Description |
|------|----------|-------------|
| Select (V) | `V` | Select, move, resize, rotate objects |
| Text (T) | `T` | Add/edit text objects |
| Shape (U) | `U` | Rectangle, ellipse, polygon, star |
| Pen (P) | `P` | Draw bezier paths |
| Upload | — | Import image/vector files |
| AI Generate | — | Prompt-to-graphic modal |

### 5.3 Toolbar & Panel Layout

```
┌────────────────────────────────────────────────────────────────────────┐
│ [Logo]  [Products ▾]  [Proof]  [Pricing]  [Save]  [Share]  [User ▾]   │
├─────────┬──────────────────────────────────────────────────┬──────────┤
│         │                                                  │          │
│  TOOLS  │              CANVAS VIEWPORT                     │  PROPS   │
│         │     ┌──────────────────────────────┐             │  PANEL   │
│  [V]    │     │                              │             │          │
│  [T]    │     │    ┌────────────────┐        │             │ Position │
│  [U]    │     │    │  PRINT AREA    │        │             │ Size     │
│  [P]    │     │    │                │        │             │ Rotation │
│  [IMG]  │     │    │   [objects]    │        │             │ Fill     │
│  [AI]   │     │    │                │        │             │ Stroke   │
│         │     │    └────────────────┘        │             │ Effects  │
│         │     │                              │             │          │
│         │     └──────────────────────────────┘             │          │
│         │                                                  │          │
│         │  [Front] [Back] [L-Sleeve] [R-Sleeve] [Label]    │          │
├─────────┴──────────────────────────────────────────────────┴──────────┤
│  LAYERS PANEL                                              [+ Layer]  │
│  ├─ Text "SUMMER 2025"                              [👁] [🔒] [≡]     │
│  ├─ Image "logo.png"                                [👁] [🔒] [≡]     │
│  └─ Shape "Rectangle"                               [👁] [🔒] [≡]     │
└────────────────────────────────────────────────────────────────────────┘
```

### 5.4 Quality Validation Rules

```typescript
interface QualityRule {
  id: string;
  name: string;
  severity: "error" | "warning" | "info";
  check: (canvas: CanvasState, printArea: PrintArea, printMethod: PrintMethod) => ValidationResult;
}

const qualityRules: QualityRule[] = [
  {
    id: "dpi-minimum",
    name: "Image Resolution",
    severity: "error",
    check: (canvas, printArea) => {
      // Check all raster images meet minimum DPI at print size
      const minDpi = 150; // error threshold
      const warnDpi = 300; // warning threshold
      // ... implementation
    },
  },
  {
    id: "min-line-width",
    name: "Minimum Line Width",
    severity: "warning",
    check: (canvas, printArea, method) => {
      // Screen print: 0.5pt min, Embroidery: 1mm min
      const limits = {
        screen: 0.5,
        embroidery: 2.83, // ~1mm in points
        dtg: 0.25,
      };
      // ... implementation
    },
  },
  {
    id: "color-count",
    name: "Color Count",
    severity: "error",
    check: (canvas, printArea, method) => {
      // Screen print: max 6 colors, Embroidery: max 15 threads
      // ... implementation
    },
  },
  {
    id: "contrast-check",
    name: "Ink/Garment Contrast",
    severity: "warning",
    check: (canvas, printArea) => {
      // WCAG-inspired contrast ratio against garment color
      // Min 3:1 for visibility
      // ... implementation
    },
  },
  {
    id: "bleed-overflow",
    name: "Bleed Area Overflow",
    severity: "error",
    check: (canvas, printArea) => {
      // Objects outside bleed boundary
      // ... implementation
    },
  },
  {
    id: "safe-area",
    name: "Safe Area Warning",
    severity: "info",
    check: (canvas, printArea) => {
      // Important elements near edges
      // ... implementation
    },
  },
];
```

### 5.5 Export Pipeline

```typescript
interface ExportConfig {
  printMethod: PrintMethod;
  placements: string[];
  format: ExportFormat;
}

type ExportFormat =
  | { type: "dtg"; format: "png"; colorSpace: "rgb"; includeUnderbase: boolean }
  | { type: "screen"; format: "psd" | "pdf"; separations: boolean; pantones: PantoneColor[] }
  | { type: "dtf"; format: "png"; gangSheet: boolean }
  | { type: "sublimation"; format: "png"; colorSpace: "cmyk"; mirror: boolean }
  | { type: "embroidery"; format: "dst" | "exp" | "pes"; preview: boolean };

// Export action flow:
// 1. Flatten canvas to working resolution
// 2. Apply print-method-specific transforms
// 3. Generate output file(s)
// 4. Store in Convex and return URLs
```

---

## 6. Pricing Engine Specification

### 6.1 Pricing Model

```typescript
interface PricingRule {
  id: string;
  type: "garment" | "print" | "setup" | "addon" | "discount";
  condition: PricingCondition;
  calculation: PricingCalculation;
}

interface PricingCondition {
  productTypes?: string[];
  printMethods?: PrintMethod[];
  minQuantity?: number;
  maxQuantity?: number;
  placements?: string[];
  sizeCategories?: ("standard" | "plus")[];
}

interface PricingCalculation {
  type: "fixed" | "per-unit" | "per-placement" | "per-color" | "per-1000-stitches" | "percentage";
  baseAmount: number;
  tiers?: { minQty: number; amount: number }[];
}

// Example pricing rules:
const pricingRules: PricingRule[] = [
  // Garment base cost
  {
    id: "garment-base",
    type: "garment",
    condition: { productTypes: ["t-shirt"] },
    calculation: {
      type: "per-unit",
      baseAmount: 4.50,
      tiers: [
        { minQty: 24, amount: 4.00 },
        { minQty: 48, amount: 3.50 },
        { minQty: 144, amount: 3.00 },
      ],
    },
  },
  // Plus size upcharge
  {
    id: "plus-size",
    type: "addon",
    condition: { sizeCategories: ["plus"] }, // 2XL+
    calculation: { type: "per-unit", baseAmount: 2.00 },
  },
  // DTG print cost
  {
    id: "dtg-print",
    type: "print",
    condition: { printMethods: ["dtg"] },
    calculation: {
      type: "per-placement",
      baseAmount: 8.00,
      tiers: [
        { minQty: 12, amount: 6.50 },
        { minQty: 24, amount: 5.00 },
        { minQty: 48, amount: 4.00 },
      ],
    },
  },
  // Screen print per color
  {
    id: "screen-per-color",
    type: "print",
    condition: { printMethods: ["screen"] },
    calculation: {
      type: "per-color",
      baseAmount: 1.25, // per unit per color
      tiers: [
        { minQty: 24, amount: 1.00 },
        { minQty: 72, amount: 0.75 },
        { minQty: 144, amount: 0.50 },
      ],
    },
  },
  // Screen setup fee
  {
    id: "screen-setup",
    type: "setup",
    condition: { printMethods: ["screen"] },
    calculation: { type: "per-color", baseAmount: 25.00 }, // per screen
  },
  // Embroidery per stitch
  {
    id: "embroidery-stitch",
    type: "print",
    condition: { printMethods: ["embroidery"] },
    calculation: { type: "per-1000-stitches", baseAmount: 0.50 },
  },
  // Embroidery digitizing
  {
    id: "embroidery-digitizing",
    type: "setup",
    condition: { printMethods: ["embroidery"] },
    calculation: { type: "fixed", baseAmount: 35.00 },
  },
  // Rush fee
  {
    id: "rush-fee",
    type: "addon",
    condition: {},
    calculation: { type: "percentage", baseAmount: 25 }, // 25% upcharge
  },
];
```

### 6.2 Price Calculation Algorithm

```typescript
function calculatePrice(input: {
  design: Design;
  quantities: { size: string; qty: number }[];
  rush: boolean;
}): PriceBreakdown {
  const { design, quantities, rush } = input;
  const totalQty = quantities.reduce((sum, q) => sum + q.qty, 0);
  
  // 1. Garment costs
  const garmentCost = calculateGarmentCost(design.product, quantities);
  
  // 2. Print costs per placement
  const printCost = design.placements
    .filter(p => p.enabled)
    .reduce((sum, placement) => {
      return sum + calculatePrintCost(
        design.printMethod,
        placement,
        totalQty
      );
    }, 0);
  
  // 3. Setup fees (one-time)
  const setupFees = calculateSetupFees(design.printMethod, design.placements);
  
  // 4. Subtotal
  let subtotal = garmentCost + printCost + setupFees;
  
  // 5. Rush fee
  const rushFee = rush ? subtotal * 0.25 : 0;
  subtotal += rushFee;
  
  // 6. Per-unit calculation
  const perUnit = (subtotal - setupFees) / totalQty;
  
  return {
    garmentCost,
    printCost,
    setupFees,
    rushFee,
    subtotal,
    perUnit,
    quantityBreaks: calculateQuantityBreaks(design, setupFees),
  };
}
```

---

## 7. User Flows

### 7.1 Primary Design-to-Order Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         DESIGN-TO-ORDER FLOW                            │
└─────────────────────────────────────────────────────────────────────────┘

[1. PRODUCT SELECTION]
     │
     │  User browses catalog or lands on product page
     │  Selects: Product type → Color → (Print method auto-suggested)
     │
     ▼
[2. DESIGN STUDIO]
     │
     │  Canvas loads with selected product/color
     │  User designs: Upload art, add text, arrange layers
     │  Real-time quality validation (DPI, contrast, etc.)
     │  Autosave every 30 seconds
     │
     ▼
[3. SIZE & QUANTITY]
     │
     │  Size matrix grid (XS–5XL)
     │  Stock availability indicators
     │  Optional: Roster upload for personalization
     │
     ▼
[4. PRICING REVIEW]
     │
     │  Live price breakdown
     │  Quantity break suggestions
     │  Turnaround estimate
     │
     ▼
[5. PROOF GENERATION]
     │
     │  Auto-generate proof PDF
     │  Placement thumbnails
     │  Dimensions, colors, specs
     │
     ▼
[6. APPROVAL]
     │
     │  Customer reviews proof
     │  E-signature confirmation
     │  OR: Request revision with comments
     │
     ▼
[7. CHECKOUT]
     │
     │  Shipping address
     │  Shipping method selection
     │  Payment (Card / ACH / Invoice)
     │
     ▼
[8. ORDER CONFIRMATION]
     │
     │  Order number assigned
     │  Confirmation email
     │  Order tracker link
     │
     ▼
[9. PRODUCTION]
     │
     │  Job ticket generated
     │  Routed to appropriate station
     │  Status updates: Queued → Printing → QC → Packing
     │
     ▼
[10. FULFILLMENT]
     │
     │  Tracking number assigned
     │  Ship notification email
     │  Delivery confirmation
     │
     ▼
[COMPLETE]
```

### 7.2 Team/Roster Order Flow

```
[1. TEAM ORGANIZER SETUP]
     │
     │  Create organization (or use existing)
     │  Invite team members (optional)
     │
     ▼
[2. DESIGN WITH PERSONALIZATION ZONES]
     │
     │  Mark name/number zones on canvas
     │  Set font, size, positioning rules
     │
     ▼
[3. ROSTER UPLOAD]
     │
     │  CSV import: Name, Number, Size
     │  Validation: duplicates, missing data
     │  Preview personalized items
     │
     ▼
[4. GROUP CHECKOUT]
     │
     │  Aggregate pricing
     │  Single payment or split (future)
     │
     ▼
[5. PRODUCTION]
     │
     │  Individual job tickets per unique item
     │  Batch grouped by size for efficiency
     │
     ▼
[COMPLETE]
```

### 7.3 Creator Storefront Flow

```
[1. CREATOR ONBOARDING]
     │
     │  Apply for creator account
     │  Connect Stripe (payouts)
     │  Set royalty percentage
     │
     ▼
[2. STOREFRONT SETUP]
     │
     │  Custom slug, branding
     │  Logo, banner, colors
     │
     ▼
[3. PUBLISH DESIGNS]
     │
     │  Select existing designs
     │  Set markup/retail price
     │  Choose available variants
     │  Optional: Campaign mode (goal, timer)
     │
     ▼
[4. CUSTOMER PURCHASES]
     │
     │  Customer visits storefront
     │  Selects product, size, quantity
     │  Checkout (standard flow)
     │
     ▼
[5. FULFILLMENT & PAYOUT]
     │
     │  Platform produces/ships
     │  Creator receives royalty via Stripe Connect
     │
     ▼
[COMPLETE]
```

---

## 8. Integration Specifications

### 8.1 Clerk Authentication

```typescript
// Webhook handler for Clerk events
// convex/functions/clerk.ts

import { httpAction } from "./_generated/server";
import { Webhook } from "svix";

export const clerkWebhook = httpAction(async (ctx, request) => {
  const payload = await request.text();
  const headers = Object.fromEntries(request.headers);
  
  const wh = new Webhook(process.env.CLERK_WEBHOOK_SECRET!);
  const event = wh.verify(payload, headers);
  
  switch (event.type) {
    case "user.created":
      await ctx.runMutation(internal.users.create, {
        clerkId: event.data.id,
        email: event.data.email_addresses[0].email_address,
        name: `${event.data.first_name} ${event.data.last_name}`,
      });
      break;
    case "user.deleted":
      await ctx.runMutation(internal.users.softDelete, {
        clerkId: event.data.id,
      });
      break;
    case "organization.created":
      await ctx.runMutation(internal.organizations.create, {
        clerkOrgId: event.data.id,
        name: event.data.name,
        slug: event.data.slug,
      });
      break;
    // ... other events
  }
  
  return new Response("OK", { status: 200 });
});
```

### 8.2 Stripe Payment Integration

```typescript
// Payment flow
// convex/functions/payments.ts

export const createPaymentIntent = action({
  args: { orderId: v.id("orders") },
  handler: async (ctx, { orderId }) => {
    const order = await ctx.runQuery(internal.orders.get, { orderId });
    
    const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
    
    const paymentIntent = await stripe.paymentIntents.create({
      amount: Math.round(order.pricing.total * 100), // cents
      currency: "usd",
      metadata: {
        orderId: orderId,
        orderNumber: order.orderNumber,
      },
    });
    
    await ctx.runMutation(internal.orders.setPaymentIntent, {
      orderId,
      paymentIntentId: paymentIntent.id,
    });
    
    return { clientSecret: paymentIntent.client_secret };
  },
});

// Webhook handler
export const stripeWebhook = httpAction(async (ctx, request) => {
  const sig = request.headers.get("stripe-signature")!;
  const body = await request.text();
  
  const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
  const event = stripe.webhooks.constructEvent(
    body,
    sig,
    process.env.STRIPE_WEBHOOK_SECRET!
  );
  
  switch (event.type) {
    case "payment_intent.succeeded":
      await ctx.runMutation(internal.orders.markPaid, {
        paymentIntentId: event.data.object.id,
      });
      break;
    case "payment_intent.payment_failed":
      await ctx.runMutation(internal.orders.markPaymentFailed, {
        paymentIntentId: event.data.object.id,
        error: event.data.object.last_payment_error?.message,
      });
      break;
  }
  
  return new Response("OK", { status: 200 });
});
```

### 8.3 Shipping (Shippo)

```typescript
// convex/functions/shipping.ts

export const getRates = action({
  args: {
    addressTo: v.object({
      name: v.string(),
      street1: v.string(),
      city: v.string(),
      state: v.string(),
      zip: v.string(),
      country: v.string(),
    }),
    parcels: v.array(v.object({
      length: v.number(),
      width: v.number(),
      height: v.number(),
      weight: v.number(),
    })),
  },
  handler: async (ctx, { addressTo, parcels }) => {
    const shippo = new Shippo({ apiKey: process.env.SHIPPO_API_KEY! });
    
    const shipment = await shippo.shipments.create({
      address_from: WAREHOUSE_ADDRESS,
      address_to: addressTo,
      parcels,
      async: false,
    });
    
    return shipment.rates.map(rate => ({
      id: rate.object_id,
      carrier: rate.provider,
      service: rate.servicelevel.name,
      price: parseFloat(rate.amount),
      estimatedDays: rate.estimated_days,
    }));
  },
});

export const purchaseLabel = action({
  args: { rateId: v.string(), orderId: v.id("orders") },
  handler: async (ctx, { rateId, orderId }) => {
    const shippo = new Shippo({ apiKey: process.env.SHIPPO_API_KEY! });
    
    const transaction = await shippo.transactions.create({
      rate: rateId,
      async: false,
    });
    
    await ctx.runMutation(internal.orders.setTracking, {
      orderId,
      trackingNumber: transaction.tracking_number,
      trackingUrl: transaction.tracking_url_provider,
      labelUrl: transaction.label_url,
    });
    
    return { trackingNumber: transaction.tracking_number };
  },
});
```

### 8.4 AI Services

```typescript
// convex/functions/ai.ts

export const generateGraphic = action({
  args: {
    prompt: v.string(),
    style: v.optional(v.string()),
    colorPalette: v.optional(v.array(v.string())),
    printMethod: v.string(),
  },
  handler: async (ctx, { prompt, style, colorPalette, printMethod }) => {
    // Build constrained prompt based on print method
    const constrainedPrompt = buildPrintSafePrompt(prompt, {
      style,
      colorPalette,
      maxColors: printMethod === "screen" ? 6 : undefined,
    });
    
    // Call Stability AI or DALL-E
    const response = await fetch("https://api.stability.ai/v1/generation/...", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.STABILITY_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        text_prompts: [{ text: constrainedPrompt }],
        cfg_scale: 7,
        height: 1024,
        width: 1024,
        samples: 1,
      }),
    });
    
    const data = await response.json();
    const imageBase64 = data.artifacts[0].base64;
    
    // Store in Convex
    const storageId = await ctx.storage.store(
      Buffer.from(imageBase64, "base64")
    );
    
    // Create asset record
    const assetId = await ctx.runMutation(internal.assets.create, {
      type: "ai-generated",
      fileType: "png",
      storageId,
      // ... other fields
    });
    
    return { assetId, url: await ctx.storage.getUrl(storageId) };
  },
});

export const upscaleImage = action({
  args: {
    assetId: v.id("assets"),
    targetDpi: v.number(),
  },
  handler: async (ctx, { assetId, targetDpi }) => {
    const asset = await ctx.runQuery(internal.assets.get, { assetId });
    
    // Use Real-ESRGAN or similar via Replicate
    const replicate = new Replicate({ auth: process.env.REPLICATE_API_TOKEN });
    
    const output = await replicate.run(
      "nightmareai/real-esrgan:42fed1c4974146d4d2414e2be2c5277c7fcf05fcc3a73abf41610695738c1d7b",
      { input: { image: asset.url, scale: 4 } }
    );
    
    // Download and store result
    // ... implementation
    
    return { newAssetId, url, newDpi };
  },
});
```

---

## 9. Security Specification

### 9.1 Authentication & Authorization

| Layer | Implementation |
|-------|----------------|
| Authentication | Clerk JWT tokens, validated on every Convex function |
| Session Management | Clerk handles session lifecycle, 7-day refresh tokens |
| RBAC | Custom role field on users table, checked in function guards |
| Organization Scoping | `organizationId` on resources, enforced in queries |

```typescript
// Authorization helper
// convex/lib/auth.ts

export async function requireAuth(ctx: QueryCtx | MutationCtx) {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) throw new ConvexError("Unauthorized");
  
  const user = await ctx.db
    .query("users")
    .withIndex("by_clerk", q => q.eq("clerkId", identity.subject))
    .unique();
  
  if (!user) throw new ConvexError("User not found");
  
  return user;
}

export async function requireRole(
  ctx: QueryCtx | MutationCtx,
  roles: UserRole[]
) {
  const user = await requireAuth(ctx);
  if (!roles.includes(user.role)) {
    throw new ConvexError("Insufficient permissions");
  }
  return user;
}

export async function requireOrgAccess(
  ctx: QueryCtx | MutationCtx,
  organizationId: Id<"organizations">,
  roles?: OrgRole[]
) {
  const user = await requireAuth(ctx);
  const org = await ctx.db.get(organizationId);
  
  if (!org) throw new ConvexError("Organization not found");
  
  const membership = org.members.find(m => m.userId === user._id);
  if (!membership) throw new ConvexError("Not a member of this organization");
  
  if (roles && !roles.includes(membership.role)) {
    throw new ConvexError("Insufficient organization permissions");
  }
  
  return { user, org, membership };
}
```

## 9. Security Specification (continued)

### 9.2 Data Protection

| Concern | Implementation |
|---------|----------------|
| Encryption at Rest | Convex default encryption |
| Encryption in Transit | TLS 1.3 enforced on all endpoints |
| PII Handling | Minimal collection; addresses encrypted; PCI-compliant via Stripe |
| File Storage | Signed URLs with expiration (15 min default); private by default |
| API Keys | Environment variables via Convex dashboard; never client-exposed |
| Input Validation | Convex validators on all function arguments; strict typing |

### 9.3 Content Security

```typescript
// Content moderation pipeline
// convex/functions/moderation.ts

export const moderateAsset = action({
  args: { assetId: v.id("assets") },
  handler: async (ctx, { assetId }) => {
    const asset = await ctx.runQuery(internal.assets.get, { assetId });
    
    // 1. AI content detection (OpenAI Moderation or AWS Rekognition)
    const moderationResult = await openai.moderations.create({
      input: asset.url,
    });
    
    const flagged = moderationResult.results[0].flagged;
    const categories = moderationResult.results[0].categories;
    
    // 2. Check for prohibited categories
    const prohibited = [
      "sexual",
      "hate",
      "violence/graphic",
      "self-harm",
    ];
    
    const violations = prohibited.filter(
      cat => categories[cat as keyof typeof categories]
    );
    
    if (violations.length > 0) {
      await ctx.runMutation(internal.assets.flag, {
        assetId,
        reason: violations,
        status: "blocked",
      });
      
      // Queue for manual review
      await ctx.runMutation(internal.moderation.createReviewTask, {
        assetId,
        autoFlags: violations,
      });
      
      return { approved: false, violations };
    }
    
    // 3. Trademark screening (optional integration)
    const trademarkHits = await checkTrademarkDatabase(asset.url);
    
    if (trademarkHits.length > 0) {
      await ctx.runMutation(internal.assets.flag, {
        assetId,
        reason: ["potential-trademark"],
        status: "pending-review",
        trademarkHits,
      });
      
      return { approved: false, pendingReview: true, trademarkHits };
    }
    
    await ctx.runMutation(internal.assets.approve, { assetId });
    return { approved: true };
  },
});
```

### 9.4 Rate Limiting & Abuse Prevention

```typescript
// Rate limiting configuration
const rateLimits = {
  // Per-user limits
  "designs:create": { window: "1h", max: 50 },
  "assets:upload": { window: "1h", max: 100 },
  "ai:generateGraphic": { window: "1d", max: 20 },
  "proofs:generate": { window: "1h", max: 30 },
  
  // Per-IP limits (unauthenticated)
  "products:list": { window: "1m", max: 60 },
  "pricing:calculate": { window: "1m", max: 30 },
};

// Implementation via Convex with Redis or in-memory store
export async function checkRateLimit(
  ctx: ActionCtx,
  key: string,
  identifier: string
): Promise<{ allowed: boolean; remaining: number; resetAt: number }> {
  const config = rateLimits[key as keyof typeof rateLimits];
  if (!config) return { allowed: true, remaining: Infinity, resetAt: 0 };
  
  const result = await ctx.runMutation(internal.rateLimit.check, {
    key: `${key}:${identifier}`,
    window: config.window,
    max: config.max,
  });
  
  if (!result.allowed) {
    throw new ConvexError({
      code: "RATE_LIMITED",
      message: `Rate limit exceeded. Try again in ${Math.ceil((result.resetAt - Date.now()) / 1000)}s`,
    });
  }
  
  return result;
}
```

### 9.5 GDPR/CCPA Compliance

```typescript
// Data export and deletion
// convex/functions/privacy.ts

export const exportUserData = action({
  args: {},
  handler: async (ctx) => {
    const user = await requireAuth(ctx);
    
    // Gather all user data
    const data = {
      profile: await ctx.runQuery(internal.users.get, { userId: user._id }),
      designs: await ctx.runQuery(internal.designs.listByUser, { userId: user._id }),
      orders: await ctx.runQuery(internal.orders.listByUser, { userId: user._id }),
      assets: await ctx.runQuery(internal.assets.listByUser, { userId: user._id }),
    };
    
    // Generate downloadable JSON
    const jsonData = JSON.stringify(data, null, 2);
    const storageId = await ctx.storage.store(Buffer.from(jsonData));
    const url = await ctx.storage.getUrl(storageId);
    
    // Send email with download link (expires in 24h)
    await sendEmail({
      to: user.email,
      template: "data-export",
      data: { downloadUrl: url },
    });
    
    return { success: true };
  },
});

export const deleteUserData = mutation({
  args: { confirmation: v.literal("DELETE_MY_DATA") },
  handler: async (ctx, { confirmation }) => {
    const user = await requireAuth(ctx);
    
    // Soft delete user record
    await ctx.db.patch(user._id, {
      deletedAt: Date.now(),
      email: `deleted-${user._id}@redacted.local`,
      name: "[Deleted User]",
    });
    
    // Schedule hard deletion of assets after retention period
    await ctx.scheduler.runAfter(
      30 * 24 * 60 * 60 * 1000, // 30 days
      internal.privacy.hardDeleteUserAssets,
      { userId: user._id }
    );
    
    // Anonymize orders (keep for accounting)
    const orders = await ctx.db
      .query("orders")
      .withIndex("by_user", q => q.eq("userId", user._id))
      .collect();
    
    for (const order of orders) {
      await ctx.db.patch(order._id, {
        shipping: {
          ...order.shipping,
          address: {
            name: "[Redacted]",
            line1: "[Redacted]",
            city: order.shipping.address.city,
            state: order.shipping.address.state,
            postalCode: order.shipping.address.postalCode.slice(0, 3) + "XX",
            country: order.shipping.address.country,
          },
        },
      });
    }
    
    return { success: true, deletionScheduledAt: Date.now() + 30 * 24 * 60 * 60 * 1000 };
  },
});
```

---

## 10. Performance Specification

### 10.1 Performance Budgets

| Metric | Target | Critical |
|--------|--------|----------|
| First Contentful Paint (FCP) | < 1.5s | < 2.5s |
| Largest Contentful Paint (LCP) | < 2.5s | < 4.0s |
| Time to Interactive (TTI) | < 3.5s | < 5.0s |
| Cumulative Layout Shift (CLS) | < 0.1 | < 0.25 |
| Canvas Initial Load | < 2.0s | < 3.5s |
| Canvas Object Add | < 50ms | < 100ms |
| Autosave Round-trip | < 500ms | < 1000ms |
| Price Calculation | < 200ms | < 500ms |
| Proof PDF Generation | < 10s | < 30s |

### 10.2 Optimization Strategies

#### Frontend Optimization

```typescript
// Canvas performance optimization
// app/lib/canvas/performance.ts

export const canvasOptimizations = {
  // Object caching for complex elements
  enableObjectCaching: true,
  
  // Render throttling during drag operations
  renderOnAddRemove: false,
  skipTargetFind: true, // during pan/zoom
  
  // Image downsampling for viewport
  maxTextureSize: 2048, // WebGL limit consideration
  
  // Layer virtualization for 50+ objects
  virtualizeThreshold: 50,
  
  // Offscreen canvas for heavy operations
  useOffscreenCanvas: true,
};

// Lazy loading for design studio
export const studioChunks = {
  core: () => import("./studio-core"), // ~150KB
  textTools: () => import("./text-tools"), // ~80KB
  imageTools: () => import("./image-tools"), // ~120KB
  aiFeatures: () => import("./ai-features"), // ~60KB
  exportPipeline: () => import("./export"), // ~90KB
};

// Font loading strategy
export async function loadFontsProgressive(fontList: string[]) {
  // Load system fonts immediately
  const systemFonts = fontList.filter(f => isSystemFont(f));
  
  // Lazy load web fonts on first use
  const webFonts = fontList.filter(f => !isSystemFont(f));
  
  for (const font of webFonts) {
    const observer = new FontFaceObserver(font);
    observer.load(null, 5000).catch(() => {
      console.warn(`Font ${font} failed to load`);
    });
  }
}
```

#### Backend Optimization

```typescript
// Convex query optimization
// convex/functions/products.ts

// Use indexes for all filtered queries
export const listProducts = query({
  args: {
    productTypeSlug: v.optional(v.string()),
    cursor: v.optional(v.string()),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, { productTypeSlug, cursor, limit = 20 }) => {
    let q = ctx.db.query("products");
    
    // Use index when filtering by type
    if (productTypeSlug) {
      const productType = await ctx.db
        .query("productTypes")
        .withIndex("by_slug", q => q.eq("slug", productTypeSlug))
        .unique();
      
      if (productType) {
        q = q.withIndex("by_type", q => q.eq("productTypeId", productType._id));
      }
    }
    
    // Paginate efficiently
    const products = await q
      .order("desc")
      .paginate({ cursor, numItems: limit });
    
    return {
      products: products.page,
      nextCursor: products.continueCursor,
    };
  },
});

// Batch operations for bulk updates
export const batchUpdateStock = mutation({
  args: {
    updates: v.array(v.object({
      variantId: v.id("productVariants"),
      sizeUpdates: v.array(v.object({
        size: v.string(),
        stock: v.number(),
      })),
    })),
  },
  handler: async (ctx, { updates }) => {
    // Process in parallel with Promise.all
    await Promise.all(
      updates.map(async ({ variantId, sizeUpdates }) => {
        const variant = await ctx.db.get(variantId);
        if (!variant) return;
        
        const newSizes = variant.sizes.map(s => {
          const update = sizeUpdates.find(u => u.size === s.size);
          return update ? { ...s, stock: update.stock } : s;
        });
        
        await ctx.db.patch(variantId, { sizes: newSizes });
      })
    );
  },
});
```

### 10.3 Caching Strategy

```typescript
// Cache layers
const cacheStrategy = {
  // CDN caching (Cloudflare/Vercel Edge)
  static: {
    productImages: "max-age=31536000, immutable", // 1 year
    fonts: "max-age=31536000, immutable",
    stockAssets: "max-age=86400, stale-while-revalidate=604800", // 1 day, 7 day stale
  },
  
  // API response caching
  api: {
    productCatalog: { ttl: 300, staleWhileRevalidate: true }, // 5 min
    sizeGuides: { ttl: 3600 }, // 1 hour
    pricingRules: { ttl: 60 }, // 1 min (can change frequently)
  },
  
  // Client-side caching (TanStack Query)
  client: {
    products: { staleTime: 5 * 60 * 1000, gcTime: 30 * 60 * 1000 },
    userDesigns: { staleTime: 30 * 1000, gcTime: 5 * 60 * 1000 },
    cart: { staleTime: 0 }, // Always fresh
  },
};
```

### 10.4 Autosave & Offline Support

```typescript
// Design autosave with conflict resolution
// app/lib/canvas/autosave.ts

import { useMutation } from "convex/react";
import { useDebouncedCallback } from "use-debounce";

export function useDesignAutosave(designId: Id<"designs">) {
  const updatePlacement = useMutation(api.designs.updatePlacement);
  const [pendingChanges, setPendingChanges] = useState<Map<string, string>>(new Map());
  const [lastSaved, setLastSaved] = useState<number>(Date.now());
  const [saveStatus, setSaveStatus] = useState<"saved" | "saving" | "error">("saved");
  
  // Debounced save (500ms after last change)
  const debouncedSave = useDebouncedCallback(
    async (placementId: string, canvasState: string) => {
      setSaveStatus("saving");
      
      try {
        await updatePlacement({
          designId,
          placementId,
          canvasState,
          dimensions: extractDimensions(canvasState),
        });
        
        setPendingChanges(prev => {
          const next = new Map(prev);
          next.delete(placementId);
          return next;
        });
        
        setLastSaved(Date.now());
        setSaveStatus("saved");
        
        // Clear from IndexedDB backup
        await clearOfflineBackup(designId, placementId);
      } catch (error) {
        setSaveStatus("error");
        
        // Store in IndexedDB for offline recovery
        await storeOfflineBackup(designId, placementId, canvasState);
      }
    },
    500,
    { maxWait: 5000 } // Force save after 5s of continuous changes
  );
  
  const queueSave = useCallback((placementId: string, canvasState: string) => {
    setPendingChanges(prev => new Map(prev).set(placementId, canvasState));
    debouncedSave(placementId, canvasState);
  }, [debouncedSave]);
  
  // Recover from offline backup on mount
  useEffect(() => {
    recoverOfflineBackups(designId).then(backups => {
      if (backups.length > 0) {
        // Prompt user to restore or discard
        showRecoveryDialog(backups);
      }
    });
  }, [designId]);
  
  return { queueSave, saveStatus, lastSaved, pendingChanges };
}

// IndexedDB offline storage
async function storeOfflineBackup(
  designId: string,
  placementId: string,
  canvasState: string
) {
  const db = await openDB("threadcraft-offline", 1, {
    upgrade(db) {
      db.createObjectStore("backups", { keyPath: ["designId", "placementId"] });
    },
  });
  
  await db.put("backups", {
    designId,
    placementId,
    canvasState,
    timestamp: Date.now(),
  });
}
```

---

## 11. Testing Specification

### 11.1 Testing Strategy

| Layer | Tool | Coverage Target |
|-------|------|-----------------|
| Unit Tests | Vitest | 80% functions |
| Component Tests | Vitest + Testing Library | Critical UI paths |
| Integration Tests | Vitest + Convex Test Helpers | All API functions |
| E2E Tests | Playwright | Core user flows |
| Visual Regression | Playwright + Percy | Design studio, proofs |
| Load Testing | k6 | Pricing engine, checkout |

### 11.2 Test Examples

```typescript
// Unit test: Pricing calculation
// tests/unit/pricing.test.ts

import { describe, it, expect } from "vitest";
import { calculatePrice } from "@/lib/pricing";

describe("Pricing Engine", () => {
  const mockDesign = {
    product: { baseCost: 4.50 },
    printMethod: "dtg",
    placements: [
      { placementId: "front", enabled: true },
      { placementId: "back", enabled: false },
    ],
  };
  
  it("calculates correct price for single placement DTG", () => {
    const result = calculatePrice({
      design: mockDesign,
      quantities: [
        { size: "S", qty: 5 },
        { size: "M", qty: 10 },
        { size: "L", qty: 5 },
      ],
      rush: false,
    });
    
    expect(result.garmentCost).toBe(90); // 20 × $4.50
    expect(result.printCost).toBe(160); // 20 × $8.00 (DTG single placement)
    expect(result.setupFees).toBe(0); // No setup for DTG
    expect(result.subtotal).toBe(250);
    expect(result.perUnit).toBe(12.50);
  });
  
  it("applies quantity breaks correctly", () => {
    const result = calculatePrice({
      design: mockDesign,
      quantities: [{ size: "M", qty: 48 }],
      rush: false,
    });
    
    // 48+ tier: $3.50 garment, $4.00 print
    expect(result.garmentCost).toBe(168); // 48 × $3.50
    expect(result.printCost).toBe(192); // 48 × $4.00
  });
  
  it("adds plus-size upcharge for 2XL+", () => {
    const result = calculatePrice({
      design: mockDesign,
      quantities: [
        { size: "M", qty: 10 },
        { size: "3XL", qty: 5 },
      ],
      rush: false,
    });
    
    // Plus size: +$2.00 per unit
    expect(result.garmentCost).toBe(10 * 4.50 + 5 * 6.50);
  });
  
  it("applies 25% rush fee", () => {
    const result = calculatePrice({
      design: mockDesign,
      quantities: [{ size: "M", qty: 10 }],
      rush: true,
    });
    
    const baseSubtotal = 45 + 80; // garment + print
    expect(result.rushFee).toBe(baseSubtotal * 0.25);
  });
});
```

```typescript
// Integration test: Design CRUD
// tests/integration/designs.test.ts

import { convexTest } from "convex-test";
import { describe, it, expect } from "vitest";
import schema from "@/convex/schema";
import { api } from "@/convex/_generated/api";

describe("Designs API", () => {
  it("creates a new design with default state", async () => {
    const t = convexTest(schema);
    
    // Setup: Create user and product
    const userId = await t.run(async (ctx) => {
      return await ctx.db.insert("users", {
        clerkId: "test-clerk-id",
        email: "test@example.com",
        role: "customer",
        taxExempt: false,
        createdAt: Date.now(),
      });
    });
    
    const productId = await t.run(async (ctx) => {
      return await ctx.db.insert("products", {
        sku: "BC3001-BLK",
        // ... product data
      });
    });
    
    // Test: Create design
    const designId = await t.mutation(api.designs.create, {
      productId,
      variantId: variantId,
      printMethod: "dtg",
      name: "Test Design",
    });
    
    // Verify
    const design = await t.run(async (ctx) => {
      return await ctx.db.get(designId);
    });
    
    expect(design).toBeDefined();
    expect(design.status).toBe("draft");
    expect(design.placements).toHaveLength(2); // front + back
    expect(design.placements[0].enabled).toBe(true);
    expect(design.placements[1].enabled).toBe(false);
  });
  
  it("validates quality checks on save", async () => {
    const t = convexTest(schema);
    
    // Setup design with low-DPI image
    // ...
    
    const result = await t.mutation(api.designs.validateQuality, {
      designId,
    });
    
    expect(result.dpiPass).toBe(false);
    expect(result.warnings).toContain("Image resolution below 150 DPI");
  });
});
```

```typescript
// E2E test: Design to checkout flow
// tests/e2e/checkout.spec.ts

import { test, expect } from "@playwright/test";

test.describe("Design to Checkout Flow", () => {
  test("complete order with single design", async ({ page }) => {
    // 1. Navigate to product
    await page.goto("/products/t-shirts/bella-canvas-3001");
    
    // 2. Select color
    await page.click('[data-color="heather-navy"]');
    await expect(page.locator('[data-selected="true"]')).toHaveAttribute(
      "data-color",
      "heather-navy"
    );
    
    // 3. Start designing
    await page.click('button:has-text("Start Designing")');
    await expect(page).toHaveURL(/\/studio\/.+/);
    
    // 4. Wait for canvas to load
    await expect(page.locator('[data-testid="canvas-container"]')).toBeVisible();
    
    // 5. Add text
    await page.click('[data-tool="text"]');
    await page.click('[data-testid="canvas-container"]');
    await page.keyboard.type("SUMMER 2025");
    
    // 6. Verify quality check passes
    await expect(page.locator('[data-testid="quality-status"]')).toHaveText("Ready");
    
    // 7. Proceed to quantities
    await page.click('button:has-text("Next: Sizes")');
    
    // 8. Enter quantities
    await page.fill('[data-size="S"]', "5");
    await page.fill('[data-size="M"]', "10");
    await page.fill('[data-size="L"]', "5");
    
    // 9. Verify pricing
    await expect(page.locator('[data-testid="total-price"]')).toContainText("$");
    
    // 10. Generate proof
    await page.click('button:has-text("Review Proof")');
    await expect(page.locator('[data-testid="proof-viewer"]')).toBeVisible();
    
    // 11. Approve proof
    await page.fill('[data-testid="signature-input"]', "Test User");
    await page.click('button:has-text("Approve & Continue")');
    
    // 12. Checkout
    await page.fill('[name="shipping.name"]', "Test User");
    await page.fill('[name="shipping.line1"]', "123 Test St");
    await page.fill('[name="shipping.city"]', "Austin");
    await page.selectOption('[name="shipping.state"]', "TX");
    await page.fill('[name="shipping.postalCode"]', "78701");
    
    // 13. Select shipping method
    await page.click('[data-shipping="ground"]');
    
    // 14. Payment (Stripe test mode)
    const stripeFrame = page.frameLocator('iframe[name^="__privateStripeFrame"]');
    await stripeFrame.locator('[name="cardnumber"]').fill("4242424242424242");
    await stripeFrame.locator('[name="exp-date"]').fill("12/30");
    await stripeFrame.locator('[name="cvc"]').fill("123");
    
    // 15. Place order
    await page.click('button:has-text("Place Order")');
    
    // 16. Verify confirmation
    await expect(page).toHaveURL(/\/orders\/TC-\d+-\w+/);
    await expect(page.locator("h1")).toContainText("Order Confirmed");
  });
});
```

### 11.3 Load Testing

```javascript
// tests/load/pricing.js (k6 script)

import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "30s", target: 50 },   // Ramp up
    { duration: "1m", target: 50 },    // Steady state
    { duration: "30s", target: 100 },  // Peak
    { duration: "1m", target: 100 },   // Sustained peak
    { duration: "30s", target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ["p(95)<500", "p(99)<1000"],
    http_req_failed: ["rate<0.01"],
  },
};

const BASE_URL = __ENV.API_URL || "https://api.threadcraft.dev";

export default function () {
  // Simulate pricing calculation requests
  const payload = JSON.stringify({
    designId: "test-design-id",
    quantities: [
      { size: "S", qty: Math.floor(Math.random() * 20) + 1 },
      { size: "M", qty: Math.floor(Math.random() * 30) + 1 },
      { size: "L", qty: Math.floor(Math.random() * 20) + 1 },
    ],
    rush: Math.random() > 0.8,
  });
  
  const res = http.post(`${BASE_URL}/api/pricing/calculate`, payload, {
    headers: { "Content-Type": "application/json" },
  });
  
  check(res, {
    "status is 200": (r) => r.status === 200,
    "response has pricing": (r) => JSON.parse(r.body).subtotal > 0,
    "response time OK": (r) => r.timings.duration < 500,
  });
  
  sleep(1);
}
```

---

## 12. Deployment & Infrastructure

### 12.1 Environment Configuration

| Environment | Purpose | URL Pattern |
|-------------|---------|-------------|
| Development | Local development | `localhost:3000` |
| Preview | PR preview deployments | `pr-{number}.threadcraft.dev` |
| Staging | Pre-production testing | `staging.threadcraft.dev` |
| Production | Live application | `app.threadcraft.dev` |

### 12.2 Environment Variables

```bash
# .env.example

# ─────────────────────────────────────────────────────────────
# CORE
# ─────────────────────────────────────────────────────────────
NODE_ENV=development
NEXT_PUBLIC_APP_URL=http://localhost:3000

# ─────────────────────────────────────────────────────────────
# CONVEX
# ─────────────────────────────────────────────────────────────
CONVEX_DEPLOYMENT=dev:your-deployment
NEXT_PUBLIC_CONVEX_URL=https://your-deployment.convex.cloud

# ─────────────────────────────────────────────────────────────
# CLERK
# ─────────────────────────────────────────────────────────────
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SECRET=whsec_...

# ─────────────────────────────────────────────────────────────
# STRIPE
# ─────────────────────────────────────────────────────────────
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# ─────────────────────────────────────────────────────────────
# SHIPPING
# ─────────────────────────────────────────────────────────────
SHIPPO_API_KEY=shippo_test_...

# ─────────────────────────────────────────────────────────────
# AI SERVICES
# ─────────────────────────────────────────────────────────────
OPENAI_API_KEY=sk-...
STABILITY_API_KEY=sk-...
REPLICATE_API_TOKEN=r8_...

# ─────────────────────────────────────────────────────────────
# STORAGE
# ─────────────────────────────────────────────────────────────
CLOUDFLARE_R2_ACCESS_KEY=...
CLOUDFLARE_R2_SECRET_KEY=...
CLOUDFLARE_R2_BUCKET=threadcraft-assets
CLOUDFLARE_R2_PUBLIC_URL=https://assets.threadcraft.dev

# ─────────────────────────────────────────────────────────────
# EMAIL
# ─────────────────────────────────────────────────────────────
RESEND_API_KEY=re_...

# ─────────────────────────────────────────────────────────────
# MONITORING
# ─────────────────────────────────────────────────────────────
SENTRY_DSN=https://...@sentry.io/...
```

### 12.3 CI/CD Pipeline

```yaml
# .github/workflows/ci.yml

name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  CONVEX_DEPLOY_KEY: ${{ secrets.CONVEX_DEPLOY_KEY }}

jobs:
  lint-and-type-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: oven-sh/setup-bun@v1
        with:
          bun-version: latest
      
      - run: bun install --frozen-lockfile
      
      - run: bun run lint
      
      - run: bun run typecheck

  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: oven-sh/setup-bun@v1
      
      - run: bun install --frozen-lockfile
      
      - run: bun run test:unit
      
      - uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info

  integration-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: oven-sh/setup-bun@v1
      
      - run: bun install --frozen-lockfile
      
      - run: bun run test:integration

  e2e-tests:
    runs-on: ubuntu-latest
    needs: [lint-and-type-check, unit-tests]
    steps:
      - uses: actions/checkout@v4
      
      - uses: oven-sh/setup-bun@v1
      
      - run: bun install --frozen-lockfile
      
      - name: Install Playwright
        run: bunx playwright install --with-deps
      
      - name: Run E2E tests
        run: bun run test:e2e
        env:
          PLAYWRIGHT_BASE_URL: ${{ secrets.STAGING_URL }}
      
      - uses: actions/upload-artifact@v3
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/

  deploy-preview:
    runs-on: ubuntu-latest
    needs: [lint-and-type-check, unit-tests, integration-tests]
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
      
      - uses: oven-sh/setup-bun@v1
      
      - run: bun install --frozen-lockfile
      
      - name: Deploy Convex Preview
        run: bunx convex deploy --preview ${{ github.head_ref }}
      
      - name: Deploy Vercel Preview
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}

  deploy-production:
    runs-on: ubuntu-latest
    needs: [lint-and-type-check, unit-tests, integration-tests, e2e-tests]
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      
      - uses: oven-sh/setup-bun@v1
      
      - run: bun install --frozen-lockfile
      
      - name: Deploy Convex Production
        run: bunx convex deploy --prod
      
      - name: Deploy Vercel Production
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: "--prod"
```

### 12.4 Monitoring & Observability

```typescript
// Sentry configuration
// app/lib/monitoring.ts

import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: process.env.NODE_ENV === "production" ? 0.1 : 1.0,
  integrations: [
    new Sentry.BrowserTracing({
      tracePropagationTargets: [
        "localhost",
        /^https:\/\/app\.threadcraft\.dev/,
      ],
    }),
  ],
  beforeSend(event, hint) {
    // Scrub sensitive data
    if (event.request?.data) {
      const data = JSON.parse(event.request.data);
      if (data.payment) delete data.payment;
      if (data.address) data.address = "[REDACTED]";
      event.request.data = JSON.stringify(data);
    }
    return event;
  },
});

// Custom performance tracking
export function trackCanvasPerformance(operation: string, duration: number) {
  Sentry.addBreadcrumb({
    category: "canvas",
    message: operation,
    level: "info",
    data: { duration },
  });
  
  if (duration > 100) {
    Sentry.captureMessage(`Slow canvas operation: ${operation}`, {
      level: "warning",
      extra: { duration },
    });
  }
}
```

---

## 13. Phased Delivery Roadmap

### Phase 1: MVP (Weeks 1–8)

**Goal:** Functional design-to-order flow for DTG T-shirts

| Week | Deliverables |
|------|--------------|
| 1–2 | Project setup, auth, product catalog schema, seed data |
| 3–4 | Design studio core: canvas, layers, uploads (PNG/SVG), text tool |
| 5 | Quality validation, DPI checks, contrast warnings |
| 6 | Pricing engine (DTG only), size/quantity matrix |
| 7 | Proof generation, approval flow, checkout integration |
| 8 | Order management, basic admin, testing, bug fixes |

**MVP Feature Checklist:**
- [x] Product selection (T-shirts, 10 colors, XS–3XL)
- [x] Front/back print placements
- [x] DTG print method only
- [x] PNG/SVG/JPG uploads
- [x] Basic text tool (Google Fonts)
- [x] Layers panel (reorder, visibility, lock)
- [x] Grid/snap, safe area guides
- [x] DPI quality warnings
- [x] Garment contrast check
- [x] Live pricing calculator
- [x] PDF proof generation
- [x] E-signature approval
- [x] Stripe checkout (card only)
- [x] Order confirmation + tracking basics
- [x] Save/load designs

### Phase 2: Enhanced Studio (Weeks 9–14)

**Goal:** Full-featured design studio with screen print support

| Week | Deliverables |
|------|--------------|
| 9–10 | Screen print: color separations, Pantone mapping, halftones |
| 11 | Advanced text: curved, effects, variable fonts |
| 12 | Shapes, pen tool, boolean operations |
| 13 | Filters, effects, pattern fills, masking |
| 14 | Templates library, brand kits |

### Phase 3: AI & Collaboration (Weeks 15–20)

**Goal:** AI-powered features and team workflows

| Week | Deliverables |
|------|--------------|
| 15–16 | AI graphic generation, vectorization, upscaling |
| 17 | AI colorway suggestions, auto-layout |
| 18–19 | Team spaces, roles, comments, version control |
| 20 | Client portals, quote requests |

### Phase 4: Production & Scale (Weeks 21–26)

**Goal:** Full production ops and creator ecosystem

| Week | Deliverables |
|------|--------------|
| 21–22 | Embroidery: digitization preview, stitch estimation |
| 23 | DTF gang sheets, sublimation support |
| 24 | Job tickets, station routing, QC workflows |
| 25 | Creator storefronts, campaign mode |
| 26 | Mockup generator, marketing assets |

### Phase 5: Polish & Optimization (Weeks 27–30)

| Week | Deliverables |
|------|--------------|
| 27 | 3D previews, fit visualizer |
| 28 | PWA offline support, performance optimization |
| 29 | Advanced analytics, inventory sync |
| 30 | Accessibility audit, documentation, launch prep |

---

## 14. Acceptance Criteria Summary

### 14.1 MVP Acceptance Criteria

**Product Selection**
- [ ] User can browse products filtered by type, color, fit
- [ ] Product page displays all available colorways with thumbnails
- [ ] Size guide shows measurements with unit toggle
- [ ] Stock availability shown per size/color

**Design Studio**
- [ ] Canvas loads in < 2 seconds on broadband connection
- [ ] User can upload PNG/SVG/JPG up to 25MB
- [ ] Uploaded images display at correct aspect ratio
- [ ] Text tool allows font selection from 50+ Google Fonts
- [ ] Objects can be moved, scaled, rotated with handles
- [ ] Layers panel shows all objects with visibility/lock toggles
- [ ] Undo/redo supports 50+ history states
- [ ] Autosave triggers every 30 seconds with visual indicator
- [ ] Safe area guides visible and toggleable
- [ ] DPI warning appears for images below 150 DPI at print size

**Pricing**
- [ ] Price updates within 200ms of quantity change
- [ ] Quantity breaks displayed with savings amount
- [ ] Setup fees (if any) itemized separately
- [ ] Per-unit price shown alongside total

**Proofing**
- [ ] PDF proof generates within 10 seconds
- [ ] Proof includes placement thumbnails, dimensions, color specs
- [ ] User can approve with typed signature
- [ ] Approval timestamp and IP logged

**Checkout**
- [ ] Shipping address validates against USPS/carrier APIs
- [ ] At least 2 shipping methods shown with prices
- [ ] Stripe payment completes without leaving page
- [ ] Order confirmation email sent within 60 seconds

**Order Tracking**
- [ ] Order status page shows current stage
- [ ] Tracking number links to carrier page when available

---

## 15. Glossary

| Term | Definition |
|------|------------|
| **DTG** | Direct-to-Garment printing; inkjet printing directly onto fabric |
| **DTF** | Direct-to-Film; prints on transfer film, then heat-pressed |
| **Screen Print** | Traditional method using mesh screens and squeegees |
| **Sublimation** | Dye-sublimation; works only on polyester; full-color, edge-to-edge |
| **Embroidery** | Needle and thread; measured in stitch count |
| **Pantone** | Standardized color matching system (PMS colors) |
| **Halftone** | Dot pattern to simulate gradients in limited-color printing |
| **LPI** | Lines Per Inch; halftone screen frequency |
| **GSM** | Grams per Square Meter; fabric weight measurement |
| **Underbase** | White ink layer beneath colors on dark garments (DTG) |
| **Bleed** | Artwork extending past trim edge to prevent white borders |
| **Safe Area** | Inner zone where critical content should remain |
| **Gang Sheet** | Multiple designs grouped on one transfer sheet (DTF) |
| **DST/EXP/PES** | Embroidery machine file formats |
| **RIP** | Raster Image Processor; software for print output |

---

## 16. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-12-06 | System | Initial specification |

---

**End of Technical Specification**