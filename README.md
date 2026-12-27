# 🧬 GroupDNA – Your WhatsApp Group Chat, Decoded

**GroupDNA** is a Python-based WhatsApp group chat analyser that explores group activity, messaging behaviour, communication patterns and personality archetypes using Python fundamentals and NumPy.

The project was developed as a minor project for **Unlox Academy**.

## 📌 Project Overview

GroupDNA processes a WhatsApp chat export (`.txt` file) and generates an analytical report about the group and its participants.

It explores questions such as:
- Who sends the most messages?
- When is the group most active?
- Which words are used most frequently?
- Who tends to be active at unusual hours?
- What are the communication patterns of each participant?
- Which personality archetype best describes each member?

## 🛠️ Technologies Used

- Python
- NumPy
- Jupyter Notebook

## 📊 Project Features

1. Dataset loading and initial inspection.
2. WhatsApp chat parsing.
3. Group overview and activity statistics.
4. Participant-wise message analysis.
5. Hourly activity analysis using a NumPy heatmap.
6. Favourite word and vocabulary analysis.
7. Response pattern analysis.
8. Silent streak analysis.
9. Behavioural scoring and exclusive personality archetype assignment.
10. Custom college-life archetype detection.

## 📷 Project Output

### 1. Group Activity Analysis

![Group Activity](GroupDNA_Activity.png)

### 2. NumPy Activity Heatmap

![Activity Heatmap](GroupDNA_Heatmap.png)

### 3. Group Behaviour Analysis

![Group Behaviour](GroupDNA_Behaviour.png)

### 4. Personality Archetype Analysis

![Personality Archetypes](GroupDNA_Archetypes.png)

## ⚙️ Project Constraints

### Allowed
- Python fundamentals
- Strings, lists, dictionaries, sets and tuples
- Loops and conditional statements
- Functions and comprehensions
- File handling
- Date and time operations
- NumPy (permitted methods only)

### Not Used
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Regular expressions (`re`)
- Collections Counter and defaultdict
- NLTK
- Scikit-learn
- External WhatsApp analysis libraries

## 🚀 How to Run

1. Download or clone this repository.
2. Ensure that `GroupDNA_Priyam.ipynb` and `hostel_bois.txt` are available in the same working directory.
3. Open the notebook using Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially, from top to bottom.
5. View the generated analytical results.

## 📁 Repository Structure

```text
GroupDNA/
│
├── GroupDNA_Priyam.ipynb
├── hostel_bois.txt
├── GroupDNA_Activity.png
├── GroupDNA_Heatmap.png
├── GroupDNA_Behaviour.png
├── GroupDNA_Archetypes.png
└── README.md
```

## 🤖 AI Assistance Disclosure

AI tools were used as learning aids during parts of the project development, including assistance with code structure, debugging and analytical implementation. The project was reviewed and developed iteratively to understand the implementation and its results.

## 🎓 Project Information

**Project:** GroupDNA – WhatsApp Group Chat Analyzer  
**Developed by:** Priyam Bhowmik  
**Programme:** B.Tech Biotechnology  
**Institution:** Noida Institute of Engineering and Technology  
**Platform:** Unlox Academy – Minor Project

---

*Built with Python, curiosity and a little help from NumPy.*
