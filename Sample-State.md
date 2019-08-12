```javascript
{
  entities: {
    users: {
      "4709ddk432": {
        id: "4709ddk432",
        firstName: "Tom",
        lastName: "Riddle",
        username: "voldemort",
        location: "Mt. Kilimanjaro",
        follows: ["54u0398u", "8398e4u0", "98298eeui"],
        followers: ["54u0322y8u", "2uo8e4u0", "982dfbksui"],
        boards: ["u03090e", "8090e092", "380eud09"],
        profilePhotoUrl:
          "https://images.unsplash.com/photo-1490818387583-1baba5e638af?ixlib=rb-"
      }
    },
    boards: {
      u03090e: {
        id: "u03090e",
        userId: "4709ddk432",
        title: "Chicken Floppers",
        description: "lorem ipsum",
        category: "DIY Arts and Crafts",
        coverPhotoUrl:
          "https://images.unsplash.com/photo-1490818387583-1baba5e638af?ixlib=rb-",
        secret: false,
        peronalization: true,
        pins: ["373o87489379"],
        collaborators: ["54u0322y8u", "2uo8e4u0", "982dfbksui"],
        sections: ["820927ee", "3039ue0892", "209ue092"]
      }
    },
    sections: {
      "3u09ue209": {
        id: "3u09ue209",
        boardId: "u03090e",
        title: "sweets",
        pins: ["373o87489373h"]
      }
    },
    pins: {
      "373o87489379": {
        id: "373o87489379",
        imgUrl: {
          id: "3u098eu",
          imgUrl:
            "https://images.unsplash.com/photo-1490818387583-1baba5e638af?ixlib=rb-"
        },
        repins: 3000,
        userId: "38309ue09f",
        boardId: null,
        sectionId: "638379r9",
        tagIds: ["3809e80", "8209809du", "2yo2he092"],
        commentIds: ["508u030e", "209u0209e", "080f9099"],
        description: "lorem ipsum"
      }
    }
  },
  session: { isAuthenticated: true, user: decodedUser },
  errors: {}
}
```