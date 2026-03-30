# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use exact terms and concepts from the lesson.

Your responses will each be evaluated out of 3 points for writing quality and 3 points for technical accuracy (6 points per question, 30 points total).

---

## Question 1 — REST Principles

The Todo Tracker API is a **RESTful** API. Identify at least **3 specific design decisions** in the API that make it RESTful, and explain what each one communicates to a client developer. Consider the URL structure, HTTP methods, and status codes used.

**Your answer here**:

---
Endpoint URLs describe the resource, not the action — /api/todos instead of /api/getTodos.
HTTP methods define the action on that resource — app.get("/api/todos") to retrieve todos and app.post("/api/todos") to create one.
Responses use proper status codes — 200 for success, 201 for a new resource created, 400 for an invalid request, and 404 for not found.

## Question 2 — Separation of Concerns

What problem is caused by mixing data logic and request/response logic in a single file? What does separating them into a model and controller enable? Be specific about what gets harder and what gets easier.

**Your answer here**:

---
Mixing data logic and request/response logic in one file ties them together in a way that makes them hard to test or reuse independently. As the app grows, the file gets harder to read, and any shared logic has to be copied instead of reused. Splitting into a model and controller means data logic can be tested, reused, and changed without touching the request/response code. The tradeoff is that following the data flow now means jumping between multiple files.

## Question 3 — Request Lifecycle

Walk through what happens, step by step, when the user clicks a checkbox to toggle a todo's `isDone` field. Name each file and function in your MVC structure that gets involved, in the order it runs, and describe what it does.

**Your answer here**:

---
main.js → handleTodosListClick: The user clicks a checkbox, this function fires, grabs the todo's id and new isDone value, then calls updateTodo from fetch-helpers.js.
fetch-helpers.js → updateTodo: Sends a PATCH request to /api/todos/:id with the new isDone value in the request body.
index.js → app.patch("/api/todos/:id"): The server receives the request and routes it to todoControllers.updateTodo.
todoControllers.js → updateTodo: Pulls the id from the URL params and isDone from the request body, then passes both into todoModel.update.
todoModel.js → update: Finds the matching todo by id, updates its isDone, and returns the updated todo back to the controller, which sends it as the response.
 Sonnet 4.6

## Question 4 — Code Sorting

Below is a `createTodo` function that does everything in one place. For each numbered line, identify whether it belongs in the **model** or the **controller**, and explain why.

```js
const createTodo = (req, res) => {
  /* 1 */ const { task } = req.body;
  /* 2 */ if (!task) return res.status(400).send({ message: 'task is required' });
  /* 3 */ const newTodo = { id: getId(), task, isDone: false };
  /* 4 */ todos.push(newTodo);
  /* 5 */ res.status(201).send(newTodo);
};
```

**Your answer here**:
Controller — req.body comes from the HTTP request, so reading it is the controller's job.
Controller — checking the request and sending an error back with res.status/res.send are both controller-only methods.
Model — creating the todo object and generating its id is data logic, so it belongs in the model.
Model — the todos array lives in the model, so pushing to it is data logic.
Controller — res.status(201).send(newTodo) sends an HTTP response back to the client, which is the controller's job.
