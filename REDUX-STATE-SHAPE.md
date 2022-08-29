# Redux State Shape:

```js
  store = {
    session: {},
    spots: {
      spotId: {
        spotData,
        Images: [
          {
            imageData
          }
        ],
        Owner: {
            ownerData
        }
      }

    },
    reviews: {
        reviewId: {
          reviewData,
          user: {userData of reviewer}
        }
    }
  }
```