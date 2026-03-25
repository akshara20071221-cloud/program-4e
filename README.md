# program-4e
# 🧪 C Programming Lab
## 📘 Experiment No: 4e
### 🔹
**Date:** 20/3/2026  
**Name:** AKshara.k 
**Register No:** 25003090 

---

## 🎯 AIM
 To write a C program to count the number of blank spaces in the given string.
---

## 🧠 ALGORITHM
1.Get a string as input from the user.
2.Count the number of blank spaces in the string using for loop and if else statements.
3.Print the result using printf() function.
---

## 💻 PROGRAM

```

#include<stdio.h>
#include<ctype.h>
#include<string.h>
int main()
{
    char str[100];
    fgets(str,sizeof(str),stdin);
    int count=0;
    for(int i=0;str[i]!='\0';i++)
    {
        if(str[i]==' ')
        count++;
    }
    printf("%d",count);
}
```

## 🖼️ OUTPUT SCREENSHOT

<img width="672" height="195" alt="image" src="https://github.com/user-attachments/assets/8ad592ea-ae67-4a12-bb71-8ba584a9c079" />

---

## ✅ RESULT
:Thus the C program to count the number of blank spaces in the given string is successfully executed.
