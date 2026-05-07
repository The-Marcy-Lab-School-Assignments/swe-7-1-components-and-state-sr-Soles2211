Short Response: Intro to React, Components, and useState
========================================================

Answer each question below. Write in complete sentences (3–5 per answer).

* * *

Question 1 — Components and JSX
-------------------------------

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A React component is a function that returns JSX. They are like reusable building blocks of different parts of the UI. JSX is an extension of JavaScript that is used within React components that is similar to HTML. The syntax is like a mix of JS and HTML. Unlike HTML, JSX has to be compiled into JS before it can be executed on the browser, otherwise a syntax error will be thrown.

* * *

Question 2 — The Build Step and Vite
------------------------------------

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

The browser cannot directly run a `.jsx` file because it can only understand plain JavaScript. Using the build step, `npm run build`, Vite compiles, or in simpler terms, translates JSX into JavaScript so the browser can understand it.,

* * *

Question 3 — useState
---------------------

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

`useState` returns

* * *

Question 4 — Lifting State Up
-----------------------------

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

**To "lift state up" means to**

* * *

Question 5 — Bug Fix
--------------------

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

    const ShoppingList = () => {
      const [items, setItems] = useState(['apples', 'bananas']);
    
      const addItem = () => {
        items.push('cherries');
        setItems(items);
      };
    
      return (
        <>
          <ul>
            {items.map((item, i) => <li key={i}>{item}</li>)}
          </ul>
          <button onClick={addItem}>Add Cherries</button>
        </>
      );
    };

**Your answer:**

* * *