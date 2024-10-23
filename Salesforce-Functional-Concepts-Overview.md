We will be exploring the functional programming capabilities in both Apex and Lightning Web Components (LWC).
Apex, being based on Java, has some functional programming features but is more limited compared to modern languages. Here are the key functional capabilities:

In Apex:


`List/collection operations with lambdas (since API v34.0)`

`List<Account> filtered = accounts.stream()`
    `.filter(acc -> acc.Revenue > 1000000)`
    `.collect(Collectors.toList());`

Basic map/filter/reduce operations

`List<Decimal> revenues = accounts.stream()`
    `.map(acc -> acc.Revenue)`
    `.collect(Collectors.toList());`

Limited immutability through the final keyword
Higher-order functions (somewhat) through interfaces


In LWC (JavaScript):


Full access to modern JavaScript functional features:

`// Pure functions`
`const calculateTotal = (items) => `
    `items.reduce((sum, item) => sum + item.amount, 0);`

`// Immutable state operations`
`@track items = [];`
`updateItems(newItem) {`
    `this.items = [...this.items, newItem]; // Creates new array`
`}`

`// Higher-order functions`
`const withLogging = (fn) => (...args) => {`
    `console.log('Before execution');`
    `const result = fn(...args);`
    `console.log('After execution');`
    `return result;`
`};`


I will be elaborating on functional patterns, for example:

* Immutable state management in LWC
* Pure function patterns in Apex
* Error handling with functional approaches
* Working with collections functionally

## Immutable state management in LWC
immutable state patterns in a proper Lightning Web Component:

### JS
`// todoList.js`
`import { LightningElement, track } from 'lwc';`

`export default class TodoList extends LightningElement {`
    `@track todos = [];`
    `newTodoText = '';`

    `// Pure function to add todo`
    `addTodo(currentTodos, todoText) {`
        `return [`
            `...currentTodos,`
            `{`
                `id: Date.now(),`
                `text: todoText,`
                `completed: false`
            `}`
        `];`
    `}`

    `// Pure function to toggle todo completion`
    `toggleTodo(currentTodos, todoId) {`
        `return currentTodos.map(todo =>`
            `todo.id === todoId`
                `? { ...todo, completed: !todo.completed }`
                `: todo`
        `);`
    `}`

    `// Pure function to remove todo`
    `removeTodo(currentTodos, todoId) {`
        `return currentTodos.filter(todo => todo.id !== todoId);`
    `}`

    `// Event handlers`
    `handleInputChange(event) {`
        `this.newTodoText = event.target.value;`
    `}`

    `handleAddTodo() {`
        `if (this.newTodoText.trim()) {`
            `// Create new array with added todo`
            `this.todos = this.addTodo(this.todos, this.newTodoText);`
            `this.newTodoText = '';`
        `}`
    `}`

    `handleToggle(event) {`
        `const todoId = parseInt(event.target.dataset.todoId);`
        `this.todos = this.toggleTodo(this.todos, todoId);`
    `}`

    `handleRemove(event) {`
        `const todoId = parseInt(event.target.dataset.todoId);`
        `this.todos = this.removeTodo(this.todos, todoId);`
    `}`
`}`

### html
`<!-- todoList.html -->`
`<template>`
    `<lightning-card title="Immutable Todo List">`
        `<div class="slds-p-around_medium">`
            `<lightning-layout>`
                `<lightning-layout-item flexibility="grow">`
                    `<lightning-input `
                        `type="text"`
                        `label="New Todo"`
                        `value={newTodoText}`
                        `onchange={handleInputChange}>`
                    `</lightning-input>`
                `</lightning-layout-item>`
                `<lightning-layout-item class="slds-p-left_small">`
                    `<lightning-button `
                        `label="Add"`
                        `onclick={handleAddTodo}>`
                    `</lightning-button>`
                `</lightning-layout-item>`
            `</lightning-layout>`

            `<ul class="slds-has-dividers_around-space slds-p-top_medium">`
                `<template for:each={todos} for:item="todo">`
                    `<li key={todo.id} class="slds-p-around_small">`
                        `<lightning-layout vertical-align="center">`
                            `<lightning-layout-item>`
                                `<lightning-input `
                                    `type="checkbox"`
                                    `checked={todo.completed}`
                                    `data-todo-id={todo.id}`
                                    `onchange={handleToggle}>`
                                `</lightning-input>`
                            `</lightning-layout-item>`
                            `<lightning-layout-item flexibility="grow" `
                                `class={todo.completed ? 'slds-text-color_weak slds-text-title_caps' : ''}>`
                                `{todo.text}`
                            `</lightning-layout-item>`
                            `<lightning-layout-item>`
                                `<lightning-button-icon `
                                    `icon-name="utility:delete"`
                                    `data-todo-id={todo.id}`
                                    `onclick={handleRemove}`
                                    `alternative-text="Delete">`
                                `</lightning-button-icon>`
                            `</lightning-layout-item>`
                        `</lightning-layout>`
                    `</li>`
                `</template>`
            `</ul>`
        `</div>`
    `</lightning-card>`
</template>

## Key differences between LWC and a functional JS framework like React:

### State Management

* LWC uses @track decorator instead of useState
* Direct property assignment instead of setter functions

`// LWC`
`@track todos = [];`
`this.todos = [...this.todos, newTodo];`

`// React (previous example)`
`const [todos, setTodos] = useState([]);`
`setTodos(prevTodos => [...prevTodos, newTodo]);`

### Template Syntax

* LWC uses <template> and different directives
* for:each instead of map()
* Different event binding syntax (onclick vs onClick)


### Component Architecture

* LWC separates HTML and JS into different files
* Uses SLDS (Salesforce Lightning Design System) components
* Different lifecycle hooks and reactive system


### Event Handling

* LWC uses event.target.dataset for data attributes
* Different event object structure
* Custom events are dispatched differently



The core principles of immutable state management remain the same:

* Pure functions for state transformations
* Creating new arrays/objects instead of mutating
* Keeping business logic separate from event handlers
* Maintaining predictable state updates