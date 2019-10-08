# CLI with Inquirer

* CLI with Inquirer is a node JS terminal editor, so there is a user interface for the data that connects to your backend. 


## Methods
* inquirer.prompt(questions) -> promise
Launch the prompt interface (inquiry session)

* inquirer.registerPrompt(name, prompt)
Register prompt plugins under name.

* inquirer.createPromptModule() -> prompt function
Create a self contained inquirer module. If you don't want to affect other libraries that also rely on inquirer when you overwrite or add new prompt types.

## Objects
* Question:
A question object is a hash containing question related values
type: (String) Type of the prompt. Defaults: input - Possible values: input, number, confirm, list, rawlist, expand, checkbox, password, editor
* Answers:
A key/value hash containing the client answers in each prompt.
* Separator:
A separator can be added to any choices array