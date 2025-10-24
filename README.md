📘 Project Overview

This project is a simple React app built using Create React App and styled with React-Bootstrap.
It includes a Navbar, a Heading, and three Bootstrap Cards arranged neatly inside the main App component.

This setup helps beginners learn how to integrate React-Bootstrap into a React application.

🛠️ Installation Steps
1️⃣ Install Required Software

Before you start, ensure the following are installed on your computer:

Node.js – Download from here

Visual Studio Code (VS Code) – Download from here

2️⃣ Create a New React App

Open your terminal or command prompt and run the following command (replace <project-name> with your own project name):

npx create-react-app <project-name>


Then navigate into your new project folder:

cd <project-name>

3️⃣ Clean Up the src Folder

Inside the src directory, delete all files except:

index.js

reportWebVitals.js

4️⃣ Create the Main Component

Create a new file named App.js inside the src folder.

You’ll build your main app here, which will include:

A React Fragment wrapping the content

A div with the className "App"

A Navbar, a Heading, and three Cards using React-Bootstrap

5️⃣ Install React Bootstrap

In your terminal, install React-Bootstrap and Bootstrap using:

npm install react-bootstrap bootstrap


Then, import Bootstrap’s CSS in your index.js file:

import 'bootstrap/dist/css/bootstrap.min.css';

6️⃣ Example App.js Structure

Below is a sample structure for your App.js file:

import React from 'react';
import { Navbar, Container, Card, Row, Col } from 'react-bootstrap';

function App() {
  return (
    <>
      <div className="App">
        <Navbar bg="dark" variant="dark">
          <Container>
            <Navbar.Brand href="#home">React Bootstrap App</Navbar.Brand>
          </Container>
        </Navbar>

        <Container className="mt-4">
          <h2 className="text-center mb-4">Welcome to My React Bootstrap App</h2>

          <Row>
            <Col md={4}>
              <Card>
                <Card.Body>
                  <Card.Title>Card One</Card.Title>
                  <Card.Text>
                    This is the first sample card using React-Bootstrap.
                  </Card.Text>
                </Card.Body>
              </Card>
            </Col>

            <Col md={4}>
              <Card>
                <Card.Body>
                  <Card.Title>Card Two</Card.Title>
                  <Card.Text>
                    Bootstrap cards make it easy to organize content.
                  </Card.Text>
                </Card.Body>
              </Card>
            </Col>

            <Col md={4}>
              <Card>
                <Card.Body>
                  <Card.Title>Card Three</Card.Title>
                  <Card.Text>
                    You can customize these cards however you like.
                  </Card.Text>
                </Card.Body>
              </Card>
            </Col>
          </Row>
        </Container>
      </div>
    </>
  );
}

export default App;

7️⃣ Run the Project

Once everything is set up, start your project using:

npm start


Your app should open automatically in your default browser at:

http://localhost:3000/

📚 References

React Official Documentation: https://react.dev/

React-Bootstrap Documentation: https://react-bootstrap.github.io/

✅ Expected Output

When your project runs successfully, you should see:

A dark-themed navbar

A centered heading

Three cards displayed in a row below the heading
