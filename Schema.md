
![CraftyDBSchemaV2](https://github.com/user-attachments/assets/bf186063-d570-4a40-88bc-19ceae6bc50e)


```

Table users {
  id integer pk unique
  firstName string
  lastName string
  shopName string
  address string
  email email
  hashedPassword password
  createdAt datetime
  updatedAt datetime
}

Table products {
  id integer pk unique
  ownerId integer
  name string
  price float
  description string
  category string
  createdAt datetime
  updatedAt datetime
}

Table reviews {
  id integer pk unique
  userId integer
  productOwnerId integer
  productId integer
  itemRating integer
  shippingRating integer
  description text
  date date
  createdAt datetime
  updatedAt datetime
}

Table shoppingCart {
  id integer pk unique
  userId integer
  total decimal
  createdAt datetime
  updatedAt datetime
}

Table cartItems {
  id integer pk unique
  cartId integer
  productId integer
  quantity integer
  createdAt datetime
  updatedAt datetime
}

Table favorites {
  id integer pk unique
  userId integer
  productId integer
  createdAt datetime
  updatedAt datetime
}

Table orders {
  id integer
  userId integer
  total decimal
  createdAt datetime
  updatedAt datetime
}

Table orderItems {
  id integer pk unique
  orderId integer
  productId integer
  quantity integer
  createdAt datetime
  updatedAt datetime
}

Table reviewImages {
  id integer pk unique
  url string
  preview boolean
  reviewId integer
  createdAt datetime
  updatedAt datetime
}

Table productImages {
  id integer pk unique
  url string
  preview boolean
  productId integer
  createdAt datetime
  updatedAt datetime
}


Ref: "products"."ownerId" < "users"."id"

Ref: "favorites"."userId" < "users"."id"

Ref: "favorites"."productId" < "products"."id"

Ref: "orderItems"."orderId" < "orders"."id"

Ref: "orderItems"."productId" < "products"."id"

Ref: "cartItems"."productId" < "products"."id"

Ref: "cartItems"."cartId" < "shoppingCart"."id"

Ref: "shoppingCart"."userId" < "users"."id"

Ref: "orders"."userId" < "users"."id"

Ref: "reviews"."userId" < "users"."id"

Ref: "reviews"."productId" < "products"."id"

Ref: "reviewImages"."reviewId" < "reviews"."id"

Ref: "productImages"."productId" < "products"."id"

Ref: "products"."ownerId" < "reviews"."productOwnerId"


```




