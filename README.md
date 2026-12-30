# Practical 3: Process Text Files Using Linux Commands

**Subject:** Linux/Unix Shell Scripting Lab  
**Course Code:** NSECIT401P  
**Institute:** S. B. Jain Institute of Technology, Management & Research, Nagpur  
**Academic Session:** 2026–27  
**Difficulty Level:** Basic

---

## 🎯 Aim

To filter, extract, sort, count, and analyse text data using Linux text-processing utilities such as `grep`, `cut`, `sort`, `uniq`, `wc`, pipes, and input/output redirection.

## 🛠️ Software / Tools Required

- Ubuntu Linux
- Bash Terminal
- Nano / Vim Text Editor
- Killercoda Online Terminal (optional)

## 📚 Concepts Used

| Command | Description |
|---|---|
| `grep` | Searches and filters specific text or records. |
| `cut` | Extracts selected columns from a file. |
| `sort` | Sorts records alphabetically or numerically. |
| `uniq` | Removes or counts adjacent duplicate records. |
| `wc` | Counts lines, words, and bytes. |
| `pipe (|)` | Passes output of one command to another. |
| `>` | Redirects output into a file. |
| `cat` | Creates and displays file contents. |

## 📂 Project Structure

```text
Practical03/
│
├── employees.txt
├── it_employees.txt
└── README.md
```

## 🚀 Procedure and Commands

### Step 1: Create Project Directory

```bash
cd ~/NSECIT401P
mkdir -p Practical03
cd Practical03
```

### Step 2: Create Employee Data File

```bash
cat > employees.txt <<'EOF'
E101,Asha,IT,45000
E102,Rohan,HR,38000
E103,Meera,IT,52000
E104,Arjun,Sales,41000
E105,Neha,IT,48000
E106,Kabir,HR,39000
E107,Meera,IT,52000
EOF
```

### Step 3: Filter IT Department Records

```bash
grep ',IT,' employees.txt
```

### Step 4: Extract Employee Names

```bash
cut -d',' -f2 employees.txt
```

### Step 5: Extract Names and Departments

```bash
cut -d',' -f2,3 employees.txt
```

### Step 6: Sort Employee Records Alphabetically

```bash
sort -t',' -k2 employees.txt
```

### Step 7: Display Unique Departments

```bash
cut -d',' -f3 employees.txt | sort | uniq
```

### Step 8: Count Employees Department-wise

```bash
cut -d',' -f3 employees.txt | sort | uniq -c
```

**Expected Output:**

```text
2 HR
4 IT
1 Sales
```

### Step 9: Count Total Lines

```bash
wc -l employees.txt
```

### Step 10: Count Total Words

```bash
wc -w employees.txt
```

### Step 11: Count Total Bytes

```bash
wc -c employees.txt
```

### Step 12: Combine grep, cut, Pipes and Redirection

```bash
grep ',IT,' employees.txt | cut -d',' -f2 > it_employees.txt
```

### Step 13: Display Extracted Employee Names

```bash
cat it_employees.txt
```

**Expected Output:**

```text
Asha
Meera
Neha
Meera
```

### Step 14: Verify Created Files

```bash
ls
```

## 📊 Expected Results

| Operation | Result |
|---|---|
| Total Employees | 7 |
| IT Department | 4 |
| HR Department | 2 |
| Sales Department | 1 |
| Unique Departments | 3 |
| Extracted IT Employee Names | 4 |

## 🎓 Learning Outcomes

- Learned to filter records using `grep`.
- Extracted specific columns using `cut`.
- Sorted records using `sort`.
- Identified duplicate records using `uniq`.
- Counted lines, words, and bytes using `wc`.
- Combined multiple commands using pipes.
- Redirected command output into separate files.

## ✅ Conclusion

Successfully performed Linux text-processing operations using `grep`, `cut`, `sort`, `uniq`, and `wc`. Learned how to combine multiple commands using pipes and save the filtered output using redirection. This practical improved understanding of Linux command-line text processing and data manipulation.

---

