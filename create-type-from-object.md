```ts
const obj = {
  name: 'Mike',
  age: 12,
  arr: [1,2],
  internalObj: {
    bar: 'baz'
  },
  foo: () => 20
}

const NFTStore = {
  artPieces: [
    {
      pieceName: "Emo Flamingos",
      price: 30,
      ownerList: [
        {
          name: "Fida Ernest",
          userID: 23849,
          purchaseDate: "09/13/2021",
        },
        {
          name: "Eric Karger",
          userID: 23510,
          purchaseDate: "09/13/2021",
        },
      ],
    },
    {
      pieceName: "Where is my bit wallet",
      price: 100,
      ownerList: [],
    },
  ],
  storeCredits: 1000,
}

const arrEl = {
      pieceName: "Emo Flamingos",
      price: 30,
      ownerList: [
        {
          name: "Fida Ernest",
          userID: 23849,
          purchaseDate: "09/13/2021",
        },
        {
          name: "Eric Karger",
          userID: 23510,
          purchaseDate: "09/13/2021",
        },
      ],
    }

    const arrEl2 = {
          name: "Fida Ernest",
          userID: 23849,
          purchaseDate: "09/13/2021",
        }
// console.log(obj.age.length)
const createType = (obj: any) => {
  let _type: any = {}
  Object.keys(obj).forEach((key: any) => {
    if (typeof obj[key] !== 'object') {
      _type[key] = typeof obj[key]
    } else {
      if (obj[key].length === undefined) {
        _type[key] = createType(obj[key])
      } else {
        let arrTypes = new Set()
        obj[key].forEach((el: any) => {
          arrTypes.add(typeof el)
        })
        _type[key] = 'Array<' + Array.from(arrTypes).join(' | ') + '>'
      }
    }
  })
  return _type
}

const objType = createType(arrEl2)
console.log(objType)
```