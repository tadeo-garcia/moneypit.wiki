- entities: {<br/>
  - users: {<br/>
 ```
  1: {
      id: 1,
      email: emailaddress@gmail.com,
      firstName: null,
      lastName: null,
      age: 40,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      email: demo@tacktivity.com,
      firstName: null,
      lastName: null,
      age: 30,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  3: {
      id: 3,
      firstName: null,
      lastName: null,
      age: 28,
      email: jondoe@gmail.com,
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
 *There will be A LOT of tacks - here are a few examples*
  - tacks: {
```
  1: {
      id: 1,
      title: "Running around",
      description: "Runners run the world.",
      website: "https://www.running.com",
      categoryId: 3,
      tackImage: "url-based-image",
      userId: 4;
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      title: "Pile",
      description: "Bunch of stuff.",
      website: "https://www.stuff.com/photos/1233",
      categoryId: 10,
      tackImage: "url-based-image",
      userId: 1,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  3: {
      id: 3,
      title: "Preperation",
      description: "How do you prepare for a big game?",
      website: "https://www.prepaware.com/tactics/preperation/meditation.jpg",
      categoryId: 21,
      tackImage: "url-based-image",
      userId: null,
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
  - boards {
```
  1: {
      id: 1,
      title: "Creative Ideas",
      userId: 1,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      title: "Kids Activities",
      userId: 1,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  3: {
      id: 3,
      title: "Cars",
      userId: 3,
      created_at: 202008041224,
      updated_at: 202008085486,
     },
  4: {
      id: 4,
      title: "Old School",
      userId: 4,
      created_at: 202008041224,
      updated_at: 202008085486,
     }
```
}
  - boardTacks {
```
  1: {
      id: 1,
      boardId: 1,
      tackId: 2,
      created_at: 202008041224,
      updated_at: 202008085486,
     }
  2: {
      id: 1,
      boardId: 1,
      tackId: 3,
      created_at: 202008041224,
      updated_at: 202008085486,
     }
  3: {
      id: 1,
      boardId: 2,
      tackId: 1,
      created_at: 202008041224,
      updated_at: 202008085486,
     }
```
}
  - categories {
```
  1: {
      id: 1,
      name: 'cars',
      created_at: 202008041224,
      updated_at: 202008085486,
     },
  2: {
      id: 1,
      name: 'beer',
      created_at: 202008041224,
      updated_at: 202008085486,
     },
  3: {
      id: 1,
      name: 'coffee mugs',
      created_at: 202008041224,
      updated_at: 202008085486,
     },
  4: {
      id: 1,
      name: 'rabbits',
      created_at: 202008041224,
      updated_at: 202008085486,
     },
```
}
  - images {
```
  1: {
      id: 1,
      objectId: 234,
      url: 'https://www.fixit.com/withahammer',
      created_at: 202008041224,
      updated_at: 202008085486,
     },
  2: {
      id: 2,
      objectId: 1245,
      url: 'https://www.pictures.com/ofelephants/withtheirbabies',
      created_at: 202008041224,
      updated_at: 202008085486,
     }
  3: {
      id: 3,
      objectId: 234,
      url: 'https://www.favoritesuperhero.com/batman-or-superman',
      created_at: 202008041224,
      updated_at: 202008085486,
     },
  4: {
      id: 4,
      objectId: 12,
      url: 'https://www.trouble.com/with-a-gobblin',
      created_at: 202008041224,
      updated_at: 202008085486,
     }
```
}