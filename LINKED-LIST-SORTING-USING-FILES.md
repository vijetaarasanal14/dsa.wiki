 1)LINKED LIST SORTING USING FILES.

#include <stdio.h>

#include <stdlib.h>

#include <string.h>

#define MAX_LEN 1000

void replace_word(char *str, const char *key, const char *replace);

int main()

 {
    FILE *fp;
    char filename[MAX_LEN], key[MAX_LEN], replace[MAX_LEN];
    char str[MAX_LEN];

    fp = fopen("input.txt", "r");

    if (fp == NULL) {
        printf("Error: could not open file.\n");
        return 1;
    }


    printf("Enter the word you want to replace: ");
    scanf("%s", key);

    printf("Enter the replacement word: ");
    scanf("%s", replace);

    while (fgets(str, MAX_LEN, fp) != NULL) {
        replace_word(str, key, replace);
        printf("%s", str);
    }


    fclose(fp);

    return 0;
}


void replace_word(char *str, const char *key, const char *replace) 
{
    int key_len = strlen(key);

    int replace_len = strlen(replace);

    int i, j, k;

    int found = 0;

    for (i = 0; str[i] != '\0'; i++)
 {
        if (str[i] == key[0]) 
{
          found = 1;

            for (j = 1, k = i + 1; key[j] != '\0'; j++, k++) {
                if (str[k] != key[j]) {
                    found = 0;
                    break;
                }

            }

            if (found==1)
                {
                for (j = 0; j < replace_len; j++) {
                    str[i + j] = replace[j];
                }

                if (replace_len < key_len) {
                    for (j = i + replace_len; str[j] != '\0'; j++) {
                        str[j + key_len - replace_len] = str[j];
                    }
                }
                else if (replace_len > key_len) {
                    for (j = strlen(str) + replace_len - key_len; j >= i + replace_len; j--) {
                        str[j] = str[j - replace_len + key_len];
                    }
                }

                i += replace_len - 1;
            }
        }
    }
}

