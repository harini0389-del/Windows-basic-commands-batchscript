# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 

# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="532" height="163" alt="image" src="https://github.com/user-attachments/assets/d74e1580-1e18-4b7b-ac84-83b0bd836b14" />

## COMMAND AND OUTPUT
Create the file Rose.txt

<img width="593" height="62" alt="image" src="https://github.com/user-attachments/assets/7ed6c72b-82db-4d08-9f11-b6dc3a480d6c" />

## COMMAND AND OUTPUT
Create the file hello.txt using echo and redirection

<img width="583" height="110" alt="image" src="https://github.com/user-attachments/assets/3d9057a1-3544-4c57-b360-9a6325b64afc" />

## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt

<img width="676" height="150" alt="image" src="https://github.com/user-attachments/assets/17da67a0-30f4-4bf6-92d2-fba8bf9b46b4" />

## COMMAND AND OUTPUT

Remove the file hello1.txt

<img width="726" height="106" alt="image" src="https://github.com/user-attachments/assets/6dae7502-d7f5-4e83-b6af-6f15091d971e" />

## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory

<img width="733" height="57" alt="image" src="https://github.com/user-attachments/assets/fa166f0b-1c6c-4f9b-b5b4-9fcbc8740d54" />

## COMMAND AND OUTPUT

List out all the associated file extensions 

## COMMAND AND OUTPUT
Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

<img width="722" height="212" alt="image" src="https://github.com/user-attachments/assets/3ff7486d-dd54-4b69-9bf4-2a9712a31637" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

```
#!/bin/bash
name="John"
echo "Hello, $name"
```

## OUTPUT

<img width="451" height="113" alt="image" src="https://github.com/user-attachments/assets/ecc4fc2a-9de5-4b3b-978f-94a985b83ae7" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.
```
#!/bin/bash

while true
do
    read -p "Enter a number: " num

    if (( num % 2 == 0 ))
    then
        echo "The number is Even."
    else
        echo "The number is Odd."
    fi

    while true
    do
        read -p "Check another number? (Y/N): " choice

        case "$choice" in
            [Yy]) break ;;
            [Nn])
                echo "Thank you!"
                exit 0
                ;;
            *)
                echo "Invalid input! Enter Y or N."
                ;;
        esac
    done
done
```

## OUTPUT
<img width="637" height="186" alt="image" src="https://github.com/user-attachments/assets/8e0b145a-0a02-42d8-a64c-5cc5e5e64d6c" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.

```
#!/bin/bash

for i in {1..5}
do
    echo "Number: $i"
done

read -p "Press Enter to continue..."
```
## OUTPUT

<img width="548" height="167" alt="image" src="https://github.com/user-attachments/assets/86d9bff9-2317-4a9f-9bc0-737747e183cc" />


Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

```
#!/bin/bash

if [ -f sample.txt ]
then
    echo "sample.txt exists"
else
    echo "sample.txt does not exist"
fi

read -p "Press Enter to continue..."
```
## OUTPUT
<img width="526" height="135" alt="image" src="https://github.com/user-attachments/assets/04095015-8174-44cc-99ce-4930536dc268" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="435" height="286" alt="image" src="https://github.com/user-attachments/assets/d178cd4d-0b8c-4c31-8155-6f6830fab706" />

# RESULT:
The commands/batch files are executed successfully.

