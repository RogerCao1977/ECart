# Shopping Cart Operations - Flow Diagram

## Overview
This document illustrates the flow of shopping cart operations in the Shopizer e-commerce platform. The shopping cart system provides comprehensive functionality for managing customer shopping sessions, supporting both authenticated and guest users.

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (REST)                         │
│             ShoppingCartApi (Controller)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Facade Layer                               │
│             ShoppingCartFacade / Impl                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Service Layer                                │
│             ShoppingCartService / Impl                       │
│             ShoppingCartCalculationService                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Data Layer                                 │
│             ShoppingCartRepository                           │
│             ShoppingCartItemRepository                       │
└─────────────────────────────────────────────────────────────┘
```

## Main Shopping Cart Operations Flow

### 1. Add Item to Cart Flow

```
┌────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Client   │    │   API       │    │   Facade      │    │   Service   │
│            │    │   Layer     │    │   Layer      │    │   Layer     │
├────────────┤    ├─────────────┤    ├──────────────┤    ├─────────────┤
│ POST /cart │───▶│ addToCart() │───▶│ addToCart()  │───▶│populateItem│
│ {itemData} │    │             │    │              │    │             │
└────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Product Validation     │
                                               │   - Check availability  │
                                               │   - Price calculation   │
                                               │   - Inventory check     │
                                               └─────────────────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Cart Creation/Update  │
                                               │   - Generate cart code  │
                                               │   - Add/update item     │
                                               │   - Calculate totals    │
                                               └─────────────────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Database Operations   │
                                               │   - Save cart           │
                                               │   - Save cart items     │
                                               └─────────────────────────┘
```

### 2. Modify Cart Item Flow

```
┌────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Client   │    │   API       │    │   Facade      │    │   Service   │
│            │    │   Layer     │    │   Layer      │    │   Layer     │
├────────────┤    ├─────────────┤    ├──────────────┤    ├─────────────┤
│PUT /cart/  │───▶│modifyCart() │───▶│modifyCart()  │───▶│Get Cart by │
│{code}      │    │             │    │              │    │   Code      │
└────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Item Modification     │
                                               │   - Update quantity     │
                                               │   - Remove if qty=0     │
                                               │   - Validate changes    │
                                               └─────────────────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Recalculate Cart      │
                                               │   - Update totals       │
                                               │   - Apply promotions    │
                                               │   - Tax calculations    │
                                               └─────────────────────────┘
```

### 3. Remove Item from Cart Flow

```
┌────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Client   │    │   API       │    │   Facade      │    │   Service   │
│            │    │   Layer     │    │   Layer      │    │   Layer     │
├────────────┤    ├─────────────┤    ├──────────────┤    ├─────────────┤
│DELETE /cart│───▶│deleteCart   │───▶│removeShopping│───▶│Find Cart &  │
│/{code}/    │    │ Item()      │    │ CartItem()   │    │   Item      │
│product/{sku}│   │             │    │              │    │             │
└────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Item Removal          │
                                               │   - Remove from cart    │
                                               │   - Update cart status  │
                                               └─────────────────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Cart Cleanup          │
                                               │   - Check if empty      │
                                               │   - Mark as obsolete    │
                                               │   - Update totals       │
                                               └─────────────────────────┘
```

### 4. Get Cart Flow

```
┌────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Client   │    │   API       │    │   Facade      │    │   Service   │
│            │    │   Layer     │    │   Layer      │    │   Layer     │
├────────────┤    ├─────────────┤    ├──────────────┤    ├─────────────┤
│GET /cart/  │───▶│ getByCode() │───▶│ getByCode()  │───▶│Get Cart by │
│  {code}    │    │             │    │              │    │   Code      │
└────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Cart Transformation   │
                                               │   - Model to DTO        │
                                               │   - Format data         │
                                               │   - Apply locale        │
                                               └─────────────────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Response Generation   │
                                               │   - ReadableShoppingCart│
                                               │   - Include items       │
                                               │   - Include totals      │
                                               └─────────────────────────┘
```

### 5. Apply Promo Code Flow

```
┌────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Client   │    │   API       │    │   Facade      │    │   Service   │
│            │    │   Layer     │    │   Layer      │    │   Layer     │
├────────────┤    ├─────────────┤    ├──────────────┤    ├─────────────┤
│POST /cart/ │───▶│modifyCart() │───▶│modifyCart()  │───▶│Get Cart by │
│{code}/     │    │             │    │              │    │   Code      │
│promo/{promo}│   │             │    │              │    │             │
└────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Promo Validation      │
                                               │   - Check validity      │
                                               │   - Check expiry        │
                                               │   - Check conditions    │
                                               └─────────────────────────┘
                                                              │
                                                              ▼
                                               ┌─────────────────────────┐
                                               │   Apply Promotion       │
                                               │   - Set promo code      │
                                               │   - Calculate discount  │
                                               │   - Update totals       │
                                               └─────────────────────────┘
```

## Key Components Interaction

### Models & DTOs

```
┌─────────────────────┐    ┌─────────────────────┐
│    Domain Models    │    │        DTOs         │
├─────────────────────┤    ├─────────────────────┤
│  ShoppingCart       │    │  ReadableShoppingCart│
│  ShoppingCartItem   │◀──▶│  ReadableShoppingCart│
│  ShoppingCartAttribute│   │  Item               │
│                     │    │  ShoppingCartData   │
│                     │    │  PersistableShopping│
│                     │    │  CartItem           │
└─────────────────────┘    └─────────────────────┘
```

### Service Dependencies

```
┌─────────────────────────────────────────────────────────────┐
│                    ShoppingCartFacade                       │
├─────────────────────────────────────────────────────────────┤
│  Dependencies:                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │ProductService   │  │CustomerService  │  │TaxService    │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │PriceService     │  │InventoryService │  │PromoService  │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow Example

### Adding Product to Cart

```
1. Client Request:
   POST /api/v1/cart
   {
     "product": 1234,
     "quantity": 2,
     "attributes": [...]
   }

2. API Validation:
   - Validate request body
   - Extract merchant store
   - Extract language

3. Facade Processing:
   - Check if cart exists (by session/code)
   - If no cart: create new cart with unique code
   - Populate shopping cart item from product

4. Service Operations:
   - Validate product availability
   - Calculate price (including variants)
   - Check inventory levels
   - Apply any automatic promotions

5. Database Operations:
   - Save/Update ShoppingCart entity
   - Save/Update ShoppingCartItem entities
   - Set relationship between cart and items

6. Response Generation:
   - Transform to ReadableShoppingCart DTO
   - Calculate totals (subtotal, tax, shipping, grand total)
   - Return cart with items and totals
```

## Error Handling Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    Exception Handling                       │
├─────────────────────────────────────────────────────────────┤
│  ResourceNotFoundException: Cart/Product not found         │
│  CartModificationException: Invalid modification          │
│  ServiceRuntimeException: General service error            │
│  ValidationException: Invalid input data                   │
└─────────────────────────────────────────────────────────────┘

Exception Flow:
API Layer → Facade Layer → Service Layer → Repository Layer
    │             │               │                │
    ▼             ▼               ▼                ▼
Global Exception Handler ← Error Response Generation
    │
    ▼
Client Error Response (4xx/5xx)
```

## Session Management

```
Guest Users:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Browser   │    │   Server    │    │  Database   │
├─────────────┤    ├─────────────┤    ├─────────────┤
│ Session ID  │───▶│ Cart Code   │───▶│  Shopping   │
│ Cart Code   │    │ Generation  │    │   Cart      │
└─────────────┘    └─────────────┘    └─────────────┘

Authenticated Users:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Browser   │    │   Server    │    │  Database   │
├─────────────┤    ├─────────────┤    ├─────────────┤
│ Auth Token  │───▶│ Customer ID │───▶│  Shopping   │
│             │    │ Cart Link   │    │   Cart      │
└─────────────┘    └─────────────┘    └─────────────┘
```

This comprehensive flow diagram illustrates how shopping cart operations are handled throughout the Shopizer platform, showing the interaction between different layers and components.