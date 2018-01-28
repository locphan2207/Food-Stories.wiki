```JavaScript
{
  entities: {
    recipes: {
      byId: {
        "2": {
          id: "2",
          author: "2",
          img_url: "...",
          rating: 3,
          difficulty: "easy",
          preparation_min: 15,
          baking_min: 0,
          resting_min: 0,
          ingredients: ["3", "4", "30", "31", "10", "102"]
          text: "...",
          comments: ["3", "5"]
        },
        "3": {
          id: "3",
          author: "9",
          img_url: "...",
          rating: 3,
          difficulty: "easy",
          preparation_min: 15,
          baking_min: 0,
          resting_min: 0,
          ingredients: ["3", "4", "2", "1", "9", "10"]
          text: "...",
          comments: ["1", "2"]
        }
      },
    },
    stories: {
      byId: {
        "2": {
          id: "2",
          author: "2",
          img_url: "...",
          text: "...",
          comments: [...]
        },
        "3": {
          id: "3",
          author: "10",
          img_url: "...",
          text: "...",
          comments: [...]
        }
      },
    }
    comments: {
      byId: {
        "1": {
          id: "1",
          user: "3",
          body: "...",
          like_num: 2
        },
        "2": {
          id: "2",
          user: "3",
          body: "...",
          like_num: 2
        },
        "3": {
          id: "3",
          user: "1",
          body: "...",
        },
        "5": {
          id: "5",
          user: "10",
          body: "...",
          like_num: 10
        }
      },
    },
    users: {
      byId: {
        "3": {
          id: "3",
          username: "...",
          pic_url: "..."
        },
        "1": {
          id: "1",
          username: "...",
          pic_url: "..."
        },
      },
    }
  },
  ui: {
  },
  session: {
  }
}
```