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
        goal: 500.00,
        progress: 300.00,
        donors: 4,
        favorite: true,
        school_id: 201,
        donation_ids: [1001, 1002],
        item_ids: [5001, 5002],
        category_ids: [9001, 9002]
     },
      2: {
        id: 2,
        title: "Computer Lab Update",
        description: "We need new laptops to replace old ones",
        about_students: "My students are primarily from low-income households",
        teacher_id: 112,
        goal: 1500.00,
        progress: 800.00,
        donors: 15,
        favorite: true,
        school_id: 305,
        donation_ids: [1005],
        item_ids: [5005],
        category_ids: [9003]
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
        display_name: "Ms. Kotch",
        school_id: 305    
      }
    },
    schools: {
      201: {
        id: 201,
        name: "Apple Elementary School",
        city: "New York",
        state: "NY",
        zip: "10001",
        grade_range: "Grades K-5",
        teacher_ids: [101],
        project_ids: [1]
      },
      305: {
        id: 305,
        name: "Einstein High School",
        city: "San Francisco",
        state: "CA",
        zip: "94016",
        grade_range: "Grades 9-12",
        teacher_ids: [112],
        project_ids: [2]
      }
    },
    donations: {
      1001: {
        id: 1001,
        display_name: "Anonymous",
        anonymous: true,
        relationship: "Alum",
        city: "New York",
        state: "NY",
        comment: "Would love to support the arts!",
        response_id: nil,
        created_at: "2020-01-01 00:00:00"
      },
      1002: {
        id: 1002,
        display_name: "Jane Doe",
        anonymous: false,
        relationship: "Parent",
        city: "Queens",
        state: "NY",
        comment: "My children are excited for this new program",
        response_id: 1002001,
        created_at: "2020-01-01 00:00:00"
      },
      1005: {
        id: 1005,
        display_name: "John Lee",
        anonymous: false,
        relationship: nil,
        city: "San Francisco",
        state: "CA",
        comment: "Happy to provide some supplies from my company",
        response_id: nil,
        created_at: "2020-01-01 00:00:00"
      }
    },
    responses: {
      1002001: {
        id: 1002001,
        display_name: "Mr. Smith",
        body: "Thank you!"
        create_at: "2020-01-01 12:00:00",
      }     
    },
    itemizations: {
      5001: {
        id: 5001,
        description: "Easel",
        cost: "300.00"
      },   
      5002: {
        id: 5002,
        description: "Paint brushes",
        cost: "200.00"
      },   
      5005: {
        id: 5005,
        description: "2 new laptops",
        cost: "1500.00"
      }
    },
    categories: {
      9001: {
        id: 9001,
        category: "Art"
      },   
      9002: {
        id: 9002,
        category: "Culture"
      },   
      9003: {
        id: 9003,
        category: "Technology"
      }   
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectForm: ["Description cannot be blank"],
    donateForm: ["Email cannot be blank"]
  },
  session: { 
    currentUserId: 700,
    is_teacher: false
  }
}
```