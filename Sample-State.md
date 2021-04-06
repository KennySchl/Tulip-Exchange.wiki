```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "John",
        last_name: "Smithing",
        balance: 1232133.00,
      },
      2: {
        id: 2,
        first_name: "Robert",
        last_name: "Thunder",
        balance: 21181.43,
      },
      3: {
        id: 3,
        first_name: "Risa",
        last_name: "Sato",
        balance: 275430221.56,
      },
    },
    stocks: {
      11: {
        symbol: "AAPL",
        name: "Apple Inc.",       
      },
      25: {
        symbol: "TSLA",
        name: "Tesla, Inc.",       
      },
    },
    watchLists: {
      name: "My First List",
      stock_ids: [1,2,3]
    },
    {
      name: "Technology",
      stock_ids: [4,5]
    },
  },
  errors: {
    login: ["Incorrect username/password combination"],
    watchList: ["You've already used that name.", "Try another."],
  },
  session: { currentUserId: 3 }
}