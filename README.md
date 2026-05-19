# fundamental-of-c-activity-activity
Execute the following programs and create a document in github with question, code and output and then upload the pdf file generated from github and also give the github link in the submission.
            #include <stdio.h>

        int countVowels(char str[])
     {
         int i = 0, count = 0;
       while (str[i] != '\0')
    {
        char ch = str[i];
        if (ch >= 'A' && ch <= 'Z')
            ch = ch + 32;

        if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u')
            count++;

        i++;
    }
    return count;
    }

    int main()
    {
      char str[100];
      printf("Enter a string: ");
      fgets(str, sizeof(str), stdin);

      printf("Number of vowels = %d\n", countVowels(str));

    return 0;
    }


##2. Write a function to reverse a string without using library functions like strrev().
                     #include <stdio.h>

       void reverseString(char str[])
      {
            int i = 0, len = 0;
            char temp;

    while (str[len] != '\0' && str[len] != '\n')
        len++;

    for (i = 0; i < len / 2; i++)
    {
        temp = str[i];
        str[i] = str[len - i - 1];
        str[len - i - 1] = temp;
        }
     }

     int main()
    {
         char str[100];

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    reverseString(str);

    printf("Reversed string: %s\n", str);

    return 0;
    }


 3. Write a program to check whether a given string is palindrome or not using functions.

        #include <stdio.h>

         int stringLength(char str[])
        {
            int len = 0;

          while (str[len] != '\0' && str[len] != '\n')
              len++;

          return len;
        }

        int isPalindrome(char str[])
        {
        int i, len = stringLength(str);

        for (i = 0; i < len / 2; i++)
        {
        if (str[i] != str[len - i - 1])
            return 0;
        }

        return 1;
        }

        int main()
        {
        char str[100];

        printf("Enter a string: ");
        fgets(str, sizeof(str), stdin);

        if (isPalindrome(str))
        printf("Palindrome\n");
        else
          printf("Not a Palindrome\n");

         return 0;
        }

    4. Write a function to calculate the length of a string manually.
     #include <stdio.h>

int stringLength(char str[])
{
    int len = 0;

    while (str[len] != '\0' && str[len] != '\n')
        len++;

    return len;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    printf("Length of the string = %d\n", stringLength(str));

    return 0;
}

5. Write a function to count the number of words in a sentence.

#include <stdio.h>

int countWords(char str[])
{
    int i = 0, words = 0, inWord = 0;

    while (str[i] != '\0')
    {
        if (str[i] != ' ' && str[i] != '\n' && str[i] != '\t')
        {
            if (inWord == 0)
            {
                words++;
                inWord = 1;
            }
        }
        else
        {
            inWord = 0;
        }

        i++;
    }

    return words;
}

int main()
{
    char str[200];

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    printf("Number of words = %d\n", countWords(str));

    return 0;
}
