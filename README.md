# oddball-code-challenge-repo-1757941441964-doe-frontend-developer

# Coding Challenge

## Problem Description
Hello John, in this challenge, you will be tasked with creating a responsive web application for a Frontend Developer position. This challenge is designed to test your skills at an intermediate level, focusing on React, TypeScript, and modern CSS practices.

## Requirements
- Create a simple React application that displays a list of users with their names and email addresses.
- Implement a search feature that filters the displayed users based on the input from a search box.
- Ensure that the application is responsive and looks good on both desktop and mobile devices.
- Write unit tests for the search functionality using Jest.

## Technical Specifications  
- Use React and TypeScript for the application.
- Use CSS/SCSS for styling.
- Ensure the application is functional and follows best practices.
- The application should be set up with a Git workflow.

## Starter Files

### File 1: `App.tsx`
```typescript
import React, { useState } from 'react';
import './App.scss';

interface User {
  id: number;
  name: string;
  email: string;
}

const users: User[] = [
  { id: 1, name: 'John Doe', email: 'john@example.com' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com' },
  { id: 3, name: 'Alice Johnson', email: 'alice@example.com' },
  { id: 4, name: 'Bob Brown', email: 'bob@example.com' },
];

const App: React.FC = () => {
  const [searchTerm, setSearchTerm] = useState('');

  const filteredUsers = users.filter(user =>
    user.name.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="app">
      <h1>User List</h1>
      <input 
        type="text" 
        placeholder="Search users..." 
        onChange={e => setSearchTerm(e.target.value)} 
      />
      <ul>
        {filteredUsers.map(user => (
          <li key={user.id}>{user.name} - {user.email}</li>
        ))}
      </ul>
    </div>
  );
};

export default App;
```

### File 2: `App.scss`  
```scss
$app-background-color: #f0f0f0;
$app-primary-color: #4CAF50;

.app {
  background-color: $app-background-color;
  padding: 20px;
  border-radius: 5px;

  h1 {
    color: $app-primary-color;
  }

  input {
    margin-bottom: 20px;
    padding: 10px;
    width: 100%;
    border: 1px solid #ccc;
    border-radius: 4px;
  }

  ul {
    list-style-type: none;
    padding: 0;

    li {
      padding: 10px;
      background: white;
      margin-bottom: 10px;
      border-radius: 3px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.2);
    }
  }
}
```

### File 3: `App.test.tsx` 
```typescript
import React from 'react';
import { render, fireEvent } from '@testing-library/react';
import App from './App';

test('filters user list based on search input', () => {
  const { getByPlaceholderText, getByText, queryByText } = render(<App />);
  const input = getByPlaceholderText('Search users...');

  fireEvent.change(input, { target: { value: 'Alice' } });

  expect(getByText('Alice Johnson - alice@example.com')).toBeInTheDocument();
  expect(queryByText('John Doe - john@example.com')).toBeNull();
});
```

## Sample Data
No additional sample data is required for this challenge as the user data is embedded in the application.

## Evaluation Criteria
- Correctness: The application works as intended and meets the requirements.
- Code Quality: The code is clean, maintainable, and follows best practices.
- Responsiveness: The application displays well on different screen sizes.
- Testing: Proper unit tests are written and cover the important functionalities.

## Submission Instructions
Please submit your solution as a ZIP file containing the source code. Include all necessary files (App.tsx, App.scss, App.test.tsx) and ensure that the application can be run with a standard React setup.