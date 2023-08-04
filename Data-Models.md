# Data Models

## User 
The User model represents a registered user in the TaskMaster application. It contains various attributes that store user information and authentication details.

The User model stores essential details about the users, such as their names, email addresses, and location coordinates. The salt and password fields are used for secure password management, while the otp and otp_expiry fields handle account verification via One-Time Passwords. The verified field keeps track of whether the user's account has been verified. The createdAt and updatedAt fields provide timestamps for the creation and last update of the user's profile.

With this User model, the TaskMaster application can efficiently manage user registration, authentication, and account verification processes.
```
"user": {
     "id": "string"
     "firstname": "string"
     "lastname": "string"
     "username": "string"
     "email": "string"
     "salt": "string"
     "password": "string"
     "longitude": "number"
     "latitude": "number"
     "otp": "string"
     "otp_expiry": "Date"
     "verified": "boolean"
     "updatedAt": "Date"
     "createdAt": "Date"
}
```

## Categories
The Categories model represents different categories that users can use to organize their tasks within the TaskMaster application. Categories allow users to group related tasks together for better organization and efficiency.

The Categories model stores information about various user-defined categories. Each category is associated with a specific user, identified by the userId field, and has a unique identifier represented by the id field. The title field holds the name of the category, and the description field can store additional details about the category.Categories can be customized by users, and the default field is used to determine whether a category is a system default category or a user-defined category. Default categories may be predefined by the application to provide users with some common categories out of the box.The createdAt and updatedAt fields capture timestamps for when the category was created and last updated, respectively. These timestamps enable tracking of category changes and aid in sorting categories by creation or modification date.With the Categories model, users can effectively manage their tasks by organizing them into different categories based on their preferences and needs within the TaskMaster application.
```
"categories": {
     "id": "string"
     "userId": "string"
     "title": "string"
     "description": "string"
     "updatedAt": "Date"
     "createdAt": "Date"
     "default": "boolean"
}
```

## Todos
The Todos model represents individual tasks in the TaskMaster application. Users can create, update, and organize their tasks within this model.

The Todos model stores information about individual tasks created by users. Each task is associated with a specific user, identified by the userId field, and has a unique identifier represented by the id field. The title field holds a brief title or description of the task, and the description field can store additional details about the task.The category field references the category to which the task belongs, utilizing a relationship with the "categories" model. This enables users to assign tasks to specific categories for better organization.The createdAt and updatedAt fields capture timestamps for when the task was created and last updated, respectively. These timestamps are useful for tracking task changes and ordering tasks based on their creation or modification date.With the Todos model, users can efficiently manage their tasks, create to-do lists, and associate tasks with relevant categories, providing a well-organized and productive experience within the TaskMaster application.
```
"todos": {
     "id": "string"
     "userId": "string"
     "title": "string"
     "description": "string"
     "category": "categories"
     "dueDate": "Date"
     "updatedAt": "Date"
     "createdAt": "Date"
}
```