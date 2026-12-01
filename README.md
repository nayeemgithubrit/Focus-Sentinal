#include<iostream>
#include<string>
using namespace std;

const int table_size=10;
class appinfo
{
public:
    string name;
    string category;
    bool distracting;
    int timelimit;
};
class hashnode
{
public:
    appinfo data;
    hashnode* next;
};
class appHashTable
{
private:
    hashnode* table[table_size];
public:
    appHashTable()
    {
        for(int i=0; i<table_size; i++)
        {
            table[i]=nullptr;
        }
    }
    int hashFunction(string key)
    {
        int sum=0;
        for(int i=0; i<key.length(); i++)
        {
            sum=sum+key[i];
        }
        return sum%table_size;
    }
    void insertApp(appinfo app)
    {
        appinfo* existing=searchApp(app.name);
        if(existing!=nullptr)
        {
            existing->category=app.category;
            existing->distracting=app.distracting;
            existing->timelimit=app.timelimit;
        }
        else
        {
            int index=hashFunction(app.name);
            hashnode* newnode=new hashnode;
            newnode->data=app;
            newnode->next=table[index];
            table[index]=newnode;
        }
    }
    appinfo* searchApp(string name)
    {
        int index=hashFunction(name);
        hashnode* current=table[index];
        while(current!=nullptr)
        {
            if(current->data.name==name)
            {
                return &current->data;
            }
            current=current->next;
        }
        return nullptr;
    }
    void displayApps()
    {
        for(int i=0; i<table_size; i++)
        {
            hashnode* current =table[i];
            while(current!=nullptr)
            {
                cout<<"App Name: "<<current->data.name<<endl;
                cout<<"Category: "<<current->data.category<<endl;
                cout<<"Distracting: "<<current->data.distracting<<endl;
                cout<<"Time limit: "<<current->data.timelimit<<endl;
                current=current->next;
            }
        }
    }
    ~appHashTable()
    {
        for(int i=0; i<table_size; i++)
        {
            hashnode* current=table[i];
            while(current!=nullptr)
            {
                hashnode* temp=current;
                current=current->next;
                delete temp;
            }
        }
    }
};
class activityNode
{
public:
    string appName;
    string category;
    int duration;
    activityNode* next;
};
class activityHistory
{
private:
    activityNode* head;
public:
    activityHistory()
    {
        head=nullptr;
    }
    void addActivity(string name, string category, int duration)
    {
        activityNode* newnode= new activityNode;
        newnode->appName=name;
        newnode->category=category;
        newnode->duration=duration;
        newnode->next=nullptr;
        if(head==nullptr)
        {
            head=newnode;
        }
        else
        {
            activityNode* current=head;
            while(current->next!=nullptr)
            {
                current=current->next;
            }
            current->next=newnode;
        }
    }
    void displayHistory()
    {
        activityNode* current=head;
        while(current!=nullptr)
        {
            cout<<"App Name: "<<current->appName<<endl;
            cout<<"Category: "<<current->category<<endl;
            cout<<"Duration: "<<current->duration<<endl;
            current=current->next;
        }
    }
    ~activityHistory()
    {
        activityNode* current=head;
        while(current!=nullptr)
        {
            activityNode* temp=current;
            current=current->next;
            delete temp;
        }
    }
};
int main()
{
    appHashTable myTable;
    appinfo app1;
    app1.name="Facebook";
    app1.category="Social Media";
    app1.distracting=true;
    app1.timelimit=15;
    appinfo app2;
    app2.name="YouTube";
    app2.category="Entertainment";
    app2.distracting=true;
    app2.timelimit=30;
    appinfo app3;
    app3.name="Notes";
    app3.category="Productivity";
    app3.distracting=false;
    app3.timelimit=90;
    myTable.insertApp(app1);
    myTable.insertApp(app2);
    myTable.insertApp(app3);
    myTable.displayApps();
    appinfo* result=myTable.searchApp("Tiktok");
    if(result!=nullptr)
    {
        cout<<endl;
        cout<<"App Found!"<<endl;
        cout<<"Name: "<<result->name<<endl;
        cout<<"Category: "<<result->category<<endl;
    }
    else
    {
        cout<<endl;
        cout<<"App Not Found!"<<endl;
    }
    cout<<endl<<endl;
    activityHistory history;
    history.addActivity("Notability","Productive",60);
    history.addActivity("Netflix","Entertainment",25);
    history.addActivity("Instagram","Social Media",9);
    cout<<"Activity History: "<<endl;
    history.displayHistory();
    
    return 0;
}
