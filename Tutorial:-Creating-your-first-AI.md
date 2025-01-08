# Training your first AI
To use this tutorial, we recommend you have basic knowledge of python syntax. If you do not and are simply looking for the code, we recommend code snippets here (TODO: ADD HYPERLINK)

### Step 1. Installing pytrainer
Skip this step if pytrainer is already installed.

Pytrainer is currently only available on **pip**. Run this command to install it: `pip install pytrainer`

Note: This will fail on a version less than 3.9, or more than 3.12. This is because pytorch lags a bit behind python versions, however recently updated to support the latest. Expect this to fail on 3.13 in the future, until a couple months after the python release.
***
### Step 2. Importing pytrainer
The most basic and essential step: importing the module.
```python
from pytrainer.text import TextAI
```
Add this to the beginning of your python file. THis will import the pytrainer TextAI module, which we will be working with today.
***
### Step 3. Initializing and training the AI.
pytrainer is made to make this step easy. If you are looking for really fine-tuned control, or learning to get a job for example, this module isn't for you.
```python
ai = TextAI()
```
It's that simple, to initialize the AI.
Now, we want to define our train data. For now, we will use simple data, however in another tutorial we will be using a dataset from the internet.
```python
training_data = {
    "How are you?": "I'm doing well, thank you! <EOS>",
    "What is your name?": "I'm an AI created by you. <EOS>",
    "Tell me a joke.": "Why don't skeletons fight each other? They don't have the guts. <EOS>"
}
```
The <EOS> token is required at the end of every response. In a future update, this may be auto-formatted.
Next, we have to start the training.
```python
ai.train(training_data)
```
This will train the AI with 30 epochs, and other default values. Learn to customize them in an advanced tutorial, or through the documentation.
This will print an output similar to this on execute, however don't run it yet.
```
Epoch 1/30 - Loss: 7.0213
Epoch 2/30 - Loss: 6.5723
...
Epoch 30/30 - Loss: 0.0518
```
***
### Step 4. Saving the AI.
To save the AI, add this line at the end of the file:
```python
ai.save("ai_model.json")
```
This will:
- Tell the module to save the AI as model.pth (This currently can not be changed)
- Tell the module to save the tokens in ai_model.json
- ai_module.json will be linked to the model.pth, so make sure to not rename model.pth, or to delete/move one without the other.
***
### Step 5. Execute the file.
Run the file using python: `python3 YOUR_FILE_HERE.py`
This should generate a result similar to the one displayed in Step 3.
***
### Step 6. Import and run the ai.
In a new file in the same directory, paste in this code:
```python
from pytrainer.text import TextAI
ai = TextAI() # Initializes the module
ai.load("ai_model.json") # Loads the AI
result = ai.prompt("How are you?" # gets the response from prompt "How are you?"
print(result) # prints the result.
```
Run it with python as shown earlier. It should print something similar to:
```
I'm doing well, thank you!
```
Ignore the warnings. These will be fixed in a future update.

To make it interactive, replace the last two lines with a loop, like this:
```python
while True:
    prompt = input("> ")
    response = ai.prompt(prompt)
    print(response)
```

## You're done!