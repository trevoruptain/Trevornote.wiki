```
{
 entities: {
    notes: {
      1: {
        id: 1
        title: "The Boy Who Cried Wolf"
        notebook: 1
        tagNames: ["Think of moral to story"]
        casualTime: "Just a moment ago"
        body: ['There once was a shepherd boy who was bored as he sat on the 
        hillside watching the village sheep. To amuse himself he took a great 
        breath and sang out, "Wolf! Wolf! The Wolf is chasing the sheep!', 
        'The villagers came running up the hill to help the boy drive the wolf 
        away. But when they arrived at the top of the hill, they found no wolf. 
        The boy laughed at the sight of their angry faces.']
      }
      2: {
        id: 2
        title: "The Fox and the Crow"
        notebook: 2
        tagNames: ["Foxes", "Talking animals", "Try with other animals"]
        casualTime: "Yesterday"
        body: ['There once was a big black crow sitting high up in the trees. In 
        his beak he had a nice, round cheese.', 'Along came a fox, as clever as 
        they come, "Mmmm," he thought. "I'd like to have a bite of that cheese. 
        It will be easy to get some...."', '"Oh crow," called fox, "if your voice
        is half as beautiful as those fine feathers I see, it would please my 
        ears to hear you sing a little melody!"']
      }
      3: {
        id: 3
        title: "The Pitcher and the Crow"
        notebook: 1
        tagNames: ["Talking animals"]
        casualTime: "3 days ago"
        body: ['There once was a crow who was terribly thirsty. He noticed a 
        bit of water at the bottom of a tall clay pitcher. Now, his beak was 
        too wide and the pitcher too thin to poke his thirsty tongue down in. 
        "What shall I do?" thought the crow. "I'll think and think! I must get 
        myself a drink!"']
      }
      4: {
        id: 3
        title: "The Boys and the Frogs"
        notebook: 1
        tagNames: ["Talking animals", "Frogs were harmed", "Finished", "Think of moral to story"]
        casualTime: "1 month ago"
        body: ['Some boys, playing near a pond, saw a number of Frogs in the water, 
        and began to pelt them with stones. They killed several of them, when one 
        of the Frogs, lifting his head out of the water, cried out: "Pray stop, my 
        boys; what is sport to you is death to us."']
      }
    }
    notebooks: {
      1: {
        id: 1
        name: "Fables with animals who are not foxes"
        notes: [1, 3, 4]
      }
      2: {
        id: 2
        name: "Stories about foxes specifically"
        notes: [2]
      }
      3: {
        id: 3
        name: "Stories about boxes specifically"
        notes: []
      }
    }
    shortcuts: {
      notes: [1, 3]
      notebooks: [2]
    }
    tags: {
      1: {
        name: "Foxes"
        notes: [2]
      }
      2: {
        name: "Talking animals"
        notes: [2, 3, 4]
      }
      3: {
        name: "Frogs were harmed"
        notes: [4]
      }
      4: {
        name: "Finished"
        notes: [4]
      }
      5: {
        name: "Think of moral to story"
        notes: [1, 4]
      }
      6: {
        name: "Try with other animals"
        notes: [2]
      }
    }
  },
  errors: {
    login: ["Username and/or password cannot be blank."]
    registration: ["Password must be at least 6 characters."]
    note: ["Note must have title."]
    notebook: ["A notebook with that name already exists."]
    tag: ["Tag name must not be blank."]
    shortcut: ["Shortcut must be assigned to a single object."]
  }
  session {
    currentUser: {
      id: 874
      email: "fableking@gmail.com"
      friendlyName: "fableking"
    }
  }
  ui {
    loading: false
    dummyUser: false
  }
}
```