```js
{
  "session": {
    "user": {
      "id": 1,
      "email": "michael@jordan.com",
      "firstName": "Michael",
      "lastName": "Jordan"
    }
  },
  "products": {
    "pagination": {
      "page": 1,
      "totalItems": 48,
      "totalPages": 2
    },
    "products": {
      "1": {
        "id": 1,
        "name": "Air Jordan 3 'Fear'",
        "subtitle": "Men's Shoes",
        "description": "Clean and supreme, the AJ3 returns with all of its classic style and grace.",
        "listPrice": 210,
        "salePrice": null,
        "articleNumber": "CT8532-080",
        "division": "Men",
        "category": "Shoes",
        "subCategory": "Lifestyle",
        "photosUrl": [
          "https://sike-dev.s3.amazonaws.com/randomurl"
        ]
      },
      "2": {
        "id": 2,
        "name": "Sike Dunk Low Retro",
        "subtitle": "Men's Shoes",
        "description": "Created for the hardwood but taken to the streets, the basketball icon returns.",
        "listPrice": 115,
        "salePrice": 97.97,
        "articleNumber": "DV0831-105",
        "division": "Men",
        "category": "Shoes",
        "subCategory": "Lifestyle",
        "photosUrl": [
          "https://sike-dev.s3.amazonaws.com/randomurl"
        ]
      }
    }
  },
  "cart": {
    "10": {
      "id": 10,
      "size": "M 10.5 / W 12",
      "quantity": 1,
      "productId": 1,
      "userId": 1,
      "name": "Air Jordan 3 'Fear'",
      "salePrice": null,
      "listPrice": 210,
      "subtitle": "Men's Shoes",
      "division": "Men",
      "category": "Shoes",
      "photosUrl": [
        "https://sike-dev.s3.amazonaws.com/randomurl"
      ]
    }
  },
  "minicart": {
    "item": {
      "id": 1,
      "name": "Air Jordan 3 'Fear'",
      "subtitle": "Men's Shoes",
      "description": "Clean and supreme, the AJ3 returns with all of its classic style and grace. Quality leather in the upper—with that luxurious elephant print texture—combines with visible Sike Air in the sole to make a comfortable, everyday icon.",
      "listPrice": 210,
      "salePrice": null,
      "articleNumber": "CT8532-080",
      "division": "Men",
      "category": "Shoes",
      "subCategory": "Lifestyle",
      "photosUrl": [
        "https://sike-dev.s3.amazonaws.com/randomurl"
      ],
      "size": "M 10.5 / W 12"
    }
  },
  "reviews": {
    "1": {
      "id": 1,
      "userId": 1,
      "productId": 1,
      "rating": 4,
      "review": "Good shoes",
      "reviewTitle": "",
      "productFit": "Runs Small",
      "productComfort": "Very Comfortable",
      "recommended": true,
      "userSize": "M 10.5 / W 12"
    },
    "2": {
      "id": 2,
      "userId": 2,
      "productId": 2,
      "rating": 5,
      "review": "Love them",
      "reviewTitle": "Stylish",
      "productFit": "True to Size",
      "productComfort": "Average",
      "recommended": true,
      "userSize": null
    }
  },
  "orderItems": {
    "1": {
      "id": 1,
      "orderId": 1,
      "productId": 1,
      "size": "M 9.5 / W 11",
      "quantity": 2,
      "price": 210,
      "createdAt": "2024-06-11T00:00:00Z",
      "name": "Air Jordan 3 'Fear'",
      "articleNumber": "CT8532-080",
      "subtitle": "Men's Shoes",
      "photosUrl": [
        "https://sike-dev.s3.amazonaws.com/randomurl"
      ]
    },
    "2": {
      "id": 2,
      "orderId": 1,
      "productId": 2,
      "size": "M 10.5 / W 12",
      "quantity": 3,
      "price": 97.97,
      "createdAt": "2024-06-11T00:00:00Z",
      "name": "Sike Dunk Low Retro",
      "articleNumber": "DV0831-105",
      "subtitle": "Men's Shoes",
      "photosUrl": [
        "https://sike-dev.s3.amazonaws.com/randomurl"
      ]
    }
  },
  "order": {
    "id": 1,
    "subtotal": 713.91,
    "shipping": 0,
    "total": 713.91,
    "createdAt": "2024-06-11T00:00:00Z",
    "orderItems": {
      "1": {
        "id": 1,
        "orderId": 1,
        "productId": 1,
        "size": "9.5",
        "quantity": 2,
        "price": 210,
        "createdAt": "2024-06-11T00:00:00Z",
        "name": "Air Jordan 3 'Fear'",
        "articleNumber": "CT8532-080",
        "subtitle": "Men's Shoes",
        "photosUrl": [
          "https://sike-dev.s3.amazonaws.com/randomurl"
        ]
      },
      "2": {
        "id": 2,
        "orderId": 1,
        "productId": 2,
        "size": "10.5",
        "quantity": 3,
        "price": 97.97,
        "createdAt": "2024-06-11T00:00:00Z",
        "name": "Sike Dunk Low Retro",
        "articleNumber": "DV0831-105",
        "subtitle": "Men's Shoes",
        "photosUrl": [
          "https://sike-dev.s3.amazonaws.com/randomurl"
        ]
      }
    }
  },
  "ui": {
    "isCartVisible": false
  },
  "form": {
    "email": "",
    "load": "EMAIL_ENTRY"
  },
  "favorites": {
    "1": {
      "productId": 1,
      "size": "M 9 / W 10.5"
    },
    "2": {
      "productId": 2,
      "size": "M 10.5 / W 12"
    }
  }
}
```