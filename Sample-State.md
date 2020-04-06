```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "Art Supplies",
        description: "We need new easels for our artroom",
        about_students: "My students are primarily from low-income households",
        teacher_id: 101,
        goal: 500.00
      },
      2: {
        id: 2,
        title: "Computer Lab Update",
        description: "We need new laptops to replace old ones",
        about_students: "My students are primarily from low-income households",
        teacher_id: 112,
        goal: 1500.00
      }
    },
    teachers: {
      101: {
        id: 101,
        display_name: "Mr. Smith",
        school_id: 201     
      },
      112: {
        id: 112,
        display_name: "Mr. Smith",
        school_id: 305    
      }
    },
    schools: {
      201: {
        name: "Apple Elementary School",
        city: "New York",
        state: "NY",
        zip: "10001",
        grade_range: "Grades K-5"
      },
      305: {
        name: "Einstein High School",
        city: "San Francisco",
        state: "CA",
        zip: "94016",
        grade_range: "Grades 9-12"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```