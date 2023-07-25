#include <stdio.h>

#include <stdlib.h>

#include <time.h>

struct Node

{

int data;

struct Node* left;

struct Node* right; };

struct Node* createNode(int data)

{

struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));

newNode->data = data;

newNode->left = newNode->right = NULL;

return newNode; }

struct Node* insertNode(struct Node* root, int data)

{

if (root == NULL) { return createNode(data); } if (data < root->data) { root->left = insertNode(root->left, data);

}

else if (data > root->data)

{

root->right = insertNode(root->right, data); }

return root;

}

struct Node* findMinNode(struct Node* node)

{

struct Node* current = node;

while (current && current->left != NULL)

{

current = current->left;
}

return current;

}

struct Node* deleteNode(struct Node* root, int data)

{

if (root == NULL)

{

return root;
}

if (data < root->data)

{ root->left = deleteNode(root->left, data);

}

else if (data > root->data)

{

root->right = deleteNode(root->right, data);
}

else

{ if (root->left == NULL)

{ struct Node* temp = root->right;

    free(root);

    return temp;

} 
else if (root->right == NULL)

{ struct Node* temp = root->left;

    free(root);

    return temp;

}

struct Node* temp = findMinNode(root->right);

root->data = temp->data;

root->right = deleteNode(root->right, temp->data);
}

return root;

}

void inorderTraversal(struct Node* root)

{

if (root != NULL) { inorderTraversal(root->left);

printf("%d ", root->data);

inorderTraversal(root->right);
}

}

int main()

{

struct Node* root = NULL;

srand(time(0)); // Seed the random number generator

int i;

// Insert random numbers into the binary tree

for ( i = 0; i < 10; i++) {

int randomNumber = rand() % 100; // Generate a random number between 0 and 99

root = insertNode(root, randomNumber);
}

printf("Binary tree before deletion: ");

inorderTraversal(root);

int numberToDelete;

printf("\nEnter a number to delete from the binary tree: ");

scanf("%d", &numberToDelete);

root = deleteNode(root, numberToDelete);

printf("Binary tree after deletion of %d: ", numberToDelete);

inorderTraversal(root);

return 0; }