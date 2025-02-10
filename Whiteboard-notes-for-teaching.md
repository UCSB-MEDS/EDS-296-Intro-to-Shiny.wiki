Write on classroom whiteboards for easy reference throughout the course:

## EDS 296 - Creating reactive outputs

### Steps:

1. Add an **input** to your **UI**
2. Add an **output** to your **UI**
3. Tell your **server** how to assemble inputs into outputs

### Rules (for #3):

- Save objects you want to display to `output$<id>`
- Build reactive objects using a `render*()` function
- Access input values with `input$<id>`

*Reactivity automatically occurs when we use an **input value** to render an **output object***

<img width="558" alt="Screenshot 2025-02-09 at 7 34 24 PM" src="https://github.com/user-attachments/assets/5619222b-b0ab-4b5c-9184-4e38bda81cb1" />
