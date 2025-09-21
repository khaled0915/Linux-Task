# Linux Task 02: File Permissions and Ownership

## 📋 Task Overview
This task demonstrates essential Linux system administration skills including file creation, permission management, and ownership control.




## 📝 Task Requirements

### Step-by-Step Instructions:

1. **Create a Directory**
   - Create a directory called `project`

2. **Create a File**
   - Inside the `project` directory, create a file named `notes.txt`
   - Add some sample text to the file using `echo` or `nano`

3. **Check File Permissions**
   - Use the `ls -l` command to check the default permissions of `notes.txt`

4. **Modify File Permissions**
   - Remove the **read permission** for the group
   - Add **execute permission** for the owner

5. **Change Ownership**
   - Change the owner of `notes.txt` to the `root` user (use `sudo`)
   - Verify the ownership change

6. **Show Final Result**
   - Display the final permissions and ownership

## 🚀 Solution Implementation

### Commands Executed:

#### 1. Directory and File Creation
```bash
# Create the project directory
mkdir project

# Navigate to the project directory
cd project

# Create notes.txt with sample content
echo "this is a sample text" > notes.txt
```

#### 2. Check Initial Permissions
```bash
# Check default permissions
ls -l notes.txt
```

#### 3. Modify File Permissions
```bash
# Remove read permission for group and add execute permission for owner
chmod u+x,g-r notes.txt
```

#### 4. Change Ownership
```bash
# Change owner to root
 sudo chown root:khaled-ubuntu notes.t
xt
```

#### 5. Verify Final Result
```bash
# Display final permissions and ownership
ls -l project/notes.txt
```

## 📸 Execution Screenshots

### Step 1: Directory creation
![Directory Creation](img-01.png)

### Step 2: file creation inside project and Initial Permissions Check
![Initial Permissions](img-02.png)

### Step 3: Permission Modification
![Permission Changes](img-03.png)

### Step 4: change ownership and Final Result
![Final Result](img-04.png)








