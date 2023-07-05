#include<stdio.h>
#include<stdlib.h>
struct node
{
    int data;
    int priority;
    struct node *next;
};
struct node *front ,*rear;
struct node *head=NULL;
void enqueue();
void dequeue();
void display();
void main()
{
    int ch;
    while(ch!=5)
    {
        printf("1.enqueue\n");
        printf("2.dequeue\n");
        printf("3.display\n");
        printf("4.exi\n");
        printf("enter the ch\n");
        scanf("%d",&ch);
        switch(ch)
        {
            case 1:enqueue();break;
               case 2:dequeue();break;
               case 3:display();break;
               case 4:exit(0);
               default : printf("invalid\n");

        }
    }
}
void enqueue()
{
    struct node *newnode;
    struct node *curr=head;
    newnode=(struct node*)malloc(sizeof(struct node));
    printf("enter the data\n");
    scanf("%d",&newnode->data);
    printf("enter the priority\n");
    scanf("%d",&newnode->priority);
    newnode->next=NULL;
    if(head==NULL)
    {
        newnode->next=head;
        head=newnode;
    }
    else if(head->priority >newnode->priority)
    {
        newnode->next=head;
        head=newnode;
    }
    else
    {
        while(curr->next!=NULL && curr->next->priority < newnode->priority)
        {
            curr=curr->next;
        }
        newnode->next=curr->next;
        curr->next=newnode;
    }
}

void dequeue()
{
    struct node*temp=head;
    head=head->next;

    free(temp);
    printf("data=%d,priority:%d is  popped\n",temp->data,temp->priority);

}
void display()
{
    struct node*temp=head;
    if (head==NULL)
    {
        printf("Queue is empty\n");
    }
    else
    {
        while(temp!=NULL)
        {
         printf("data=%d\t,priority:%d\n",temp->data,temp->priority);
         temp=temp->next;
        }

    }
}
