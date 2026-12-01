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



then.....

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
    int totalDuration(string name)
    {
        int total=0;
        activityNode* current=head;
        while(current!=nullptr)
        {
            if(current->appName==name)
            {
                total=total+current->duration;
            }
            current=current->next;
        }
        return total;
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
class graphNode
{
public: 
    string appName;
    int weight;
    graphNode* next;

};
class appGraph
{
private:
    graphNode* adjacencyList[8];
public:
    appGraph()
    {
        for(int i=0; i<8; i++)
        {
            adjacencyList[i]=nullptr;
        }
    }
    int getIndex(string name)
    {
        if(name=="Facebook")
            return 0;
        else if(name=="YouTube")
            return 1;
        else if(name=="Notes")
            return 2;
        else if(name=="Instagram")
            return 3;
        else if(name=="WhatsApp")
            return 4;
        else if(name=="Teams")
            return 5;
        else if(name=="Netflix")
            return 6;
        else if(name=="Temple Run")
            return 7;
        else
            return -1;
    }
    void addTransition(string from, string to)
    {
        int fromIndex=getIndex(from);
        int toIndex=getIndex(to);
        if(fromIndex==-1||toIndex==-1)
        {
            return;
        }
        graphNode* current=adjacencyList[fromIndex];
        while(current!=nullptr)
        {
            if(current->appName==to)
            {
                current->weight++;
                return;
            }
            current=current->next;
        }
        graphNode* newnode=new graphNode;
        newnode->appName=to;
        newnode->weight=1;
        newnode->next=adjacencyList[fromIndex];
        adjacencyList[fromIndex]=newnode;
    }
    string getAppName(int index)
    {
         if(index==0)
            return "Facebook";
        else if(index==1)
            return "YouTube";
        else if(index==2)
            return "Notes";
        else if(index==3)
            return "Instagram";
        else if(index==4)
            return "WhatsApp";
        else if(index==5)
            return "Teams";
        else if(index==6)
            return "Netflix";
        else if(index==7)
            return "Temple Run";
        return "Unknown";
    }
    void displayGraph()
    {
        for(int i=0; i<8; i++)
        {
            graphNode* current=adjacencyList[i];
            while(current!=nullptr)
            {
                cout<<getAppName(i)<<" -> "<<current->appName;
                cout<<" (Transitions: "<<current->weight<<")"<<endl;
                current=current->next;
            }
        }
    }
    int totalTransitions(string name)
    {
        int total=0;
        for(int i=0; i<8; i++)
        {
            graphNode* current=adjacencyList[i];
            while(current!=nullptr)
            {
                if(getAppName(i)==name)
                {
                    total=total+current->weight;
                }
                if(current->appName==name)
                {
                    total=total+current->weight;
                }
                current=current->next;
            }
        }
    return total;
    }
    ~appGraph()
    {
        for(int i=0; i<8; i++)
        {
            graphNode* current=adjacencyList[i];

            while(current!=nullptr)
            {
                graphNode* temp=current;
                current=current->next;
                delete temp;
            }
        }
    }
};
class heapNode
{
public:
    string appName;
    int score;
};
class maxHeap
{
private:
    heapNode heap[8];
    int size;
public:
    maxHeap()
    {
        size=0;
    }
    void insert(string name, int score)
    {
        if(size==8)
        {
            cout<<"Heap is full!"<<endl;
            return;
        }
        int index=size;
        heap[index].appName=name;
        heap[index].score=score;
        size++;
        heapUp(index);
    }
    void heapUp(int index)
    {
        while(index>0)
        {
            int parent=(index-1)/2;
            if(heap[index].score>heap[parent].score)
            {   
                heapNode temp=heap[index];
                heap[index]=heap[parent];
                heap[parent]=temp;
                index=parent;
            }
            else
            {
                break;
            }
        }
    }
    void displayHeap()
    {
        for(int i=0; i<size; i++)
        {
            cout<<heap[i].appName<<" - Score: "<<heap[i].score<<endl;
        }
    }
};
int calculateScore(int duration, int transitions)
{
    int score=(2*duration)+(3*transitions);
    if(score>100)
    {
        score=100;
    }
    return score;
}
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
    appinfo app4;
    app4.name="Instagram";
    app4.category="Social Media";
    app4.distracting=true;
    app4.timelimit=15;
    appinfo app5;
    app5.name="WhatsApp";
    app5.category="Social Media";
    app5.distracting=true;
    app5.timelimit=25;
    appinfo app6;
    app6.name="Teams";
    app6.category="Productivity";
    app6.distracting=false;
    app6.timelimit=60;
    appinfo app7;
    app7.name="Netflix";
    app7.category="Entertainment";
    app7.distracting=true;
    app7.timelimit=25;
    appinfo app8;
    app8.name="Temple Run";
    app8.category="Entertainment";
    app8.distracting=true;
    app8.timelimit=10;
    myTable.insertApp(app1);
    myTable.insertApp(app2);
    myTable.insertApp(app3);
    myTable.insertApp(app4);
    myTable.insertApp(app5);
    myTable.insertApp(app6);
    myTable.insertApp(app7);
    myTable.insertApp(app8);
    myTable.displayApps();
    cout<<endl<<endl;
    activityHistory history;
    int duration;
    appGraph graph;
    maxHeap myHeap;
    string appName;
    string previousApp="";
    while(true)
    {
        cout<<"Enter app name (or Stop to Finish): ";
        getline(cin,appName);
        if(appName=="Stop")
        {
            break;
        }
        appinfo* result=myTable.searchApp(appName);
        if(result!=nullptr)
        {
            cout<<"App Found!"<<endl;
            cout<<"Category: "<<result->category<<endl;
            cout<<"Distracting: "<<result->distracting<<endl;
            cout<<"Time Limit: "<<result->timelimit<<" minutes"<<endl;
            cout<<"Enter usage duration: ";
            cin>>duration;
            cin.ignore();
            history.addActivity(result->name,result->category,duration);
            if(duration>result->timelimit)
            {
                cout<<"WARNING!! Time Limit Exceeded!"<<endl;
                cout<<"Exceeded by "<<duration-result->timelimit<<" mins"<<endl;
            }
            else
            {
                cout<<"You are within your time limit."<<endl;
            }
            if(previousApp!="")
            {
                graph.addTransition(previousApp,appName);
            }
            previousApp=appName;
        }
        else
        {
            cout<<"App Not Found!"<<endl;
        }
    }
    cout<<endl;
    cout<<"Activity History:"<<endl;
    history.displayHistory();
    cout<<endl;
    cout<<"App Transition Graph: "<<endl;
    graph.displayGraph();
    cout<<endl;
    cout<<"Distraction Scores:"<<endl;
    for(int i=0; i<8; i++)
    {
        string name;
    if(i==0)
    {
        name="Facebook";
    }
    else if (i==1)
    {
        name="YouTube";
    }
    else if (i==2)
    {
        name="Notes";
    }
    else if (i==3)
    {
        name="Instagram";
    }
    else if (i==4)
    {
        name="WhatsApp";
    }
    else if (i==5)
    {
        name="Teams";
    }
    else if (i==6)
    {
        name="Netflix";
    }
    else if (i==7)
    {
        name="Temple Run";
    }
    appinfo* result=myTable.searchApp(name);

    if(result->distracting==true)
    {
        int total=history.totalDuration(name);
        int transitions=graph.totalTransitions(name);

        int score=calculateScore(total,transitions);

        if(total>0)
        {
            cout<<name<<" - Score: "<<score<<endl;
            myHeap.insert(name,score);
        }
    }
}

**Final Code: **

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
    int totalDuration(string name)
    {
        int total=0;
        activityNode* current=head;
        while(current!=nullptr)
        {
            if(current->appName==name)
            {
                total=total+current->duration;
            }
            current=current->next;
        }
        return total;
    }
    int totalSessions()
    {
        int count=0;
        activityNode* current=head;
        while(current!=nullptr)
        {
            count++;
            current=current->next;
        }
        return count;
    }
    int totalUsageTime()
    {
        int total=0;
        activityNode* current=head;
        while(current!=nullptr)
        {
            total=total+current->duration;
            current=current->next;
        }
        return total;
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
class graphNode
{
public: 
    string appName;
    int weight;
    graphNode* next;

};
class appGraph
{
private:
    graphNode* adjacencyList[8];
public:
    appGraph()
    {
        for(int i=0; i<8; i++)
        {
            adjacencyList[i]=nullptr;
        }
    }
    int getIndex(string name)
    {
        if(name=="Facebook")
            return 0;
        else if(name=="YouTube")
            return 1;
        else if(name=="Notes")
            return 2;
        else if(name=="Instagram")
            return 3;
        else if(name=="WhatsApp")
            return 4;
        else if(name=="Teams")
            return 5;
        else if(name=="Netflix")
            return 6;
        else if(name=="Temple Run")
            return 7;
        else
            return -1;
    }
    void addTransition(string from, string to)
    {
        int fromIndex=getIndex(from);
        int toIndex=getIndex(to);
        if(fromIndex==-1||toIndex==-1)
        {
            return;
        }
        graphNode* current=adjacencyList[fromIndex];
        while(current!=nullptr)
        {
            if(current->appName==to)
            {
                current->weight++;
                return;
            }
            current=current->next;
        }
        graphNode* newnode=new graphNode;
        newnode->appName=to;
        newnode->weight=1;
        newnode->next=adjacencyList[fromIndex];
        adjacencyList[fromIndex]=newnode;
    }
    string getAppName(int index)
    {
         if(index==0)
            return "Facebook";
        else if(index==1)
            return "YouTube";
        else if(index==2)
            return "Notes";
        else if(index==3)
            return "Instagram";
        else if(index==4)
            return "WhatsApp";
        else if(index==5)
            return "Teams";
        else if(index==6)
            return "Netflix";
        else if(index==7)
            return "Temple Run";
        return "Unknown";
    }
    void displayGraph()
    {
        for(int i=0; i<8; i++)
        {
            graphNode* current=adjacencyList[i];
            while(current!=nullptr)
            {
                cout<<getAppName(i)<<" -> "<<current->appName;
                cout<<" (Transitions: "<<current->weight<<")"<<endl;
                current=current->next;
            }
        }
    }
    int totalTransitions(string name)
    {
        int total=0;
        for(int i=0; i<8; i++)
        {
            graphNode* current=adjacencyList[i];
            while(current!=nullptr)
            {
                if(getAppName(i)==name)
                {
                    total=total+current->weight;
                }
                if(current->appName==name)
                {
                    total=total+current->weight;
                }
                current=current->next;
            }
        }
    return total;
    }
    ~appGraph()
    {
        for(int i=0; i<8; i++)
        {
            graphNode* current=adjacencyList[i];

            while(current!=nullptr)
            {
                graphNode* temp=current;
                current=current->next;
                delete temp;
            }
        }
    }
};
class heapNode
{
public:
    string appName;
    int score;
};
class maxHeap
{
private:
    heapNode heap[8];
    int size;
public:
    maxHeap()
    {
        size=0;
    }
    void insert(string name, int score)
    {
        if(size==8)
        {
            cout<<"Heap is full!"<<endl;
            return;
        }
        int index=size;
        heap[index].appName=name;
        heap[index].score=score;
        size++;
        heapUp(index);
    }
    void heapUp(int index)
    {
        while(index>0)
        {
            int parent=(index-1)/2;
            if(heap[index].score>heap[parent].score)
            {   
                heapNode temp=heap[index];
                heap[index]=heap[parent];
                heap[parent]=temp;
                index=parent;
            }
            else
            {
                break;
            }
        }
    }
    void displayHeap()
    {
        for(int i=0; i<size; i++)
        {
            cout<<heap[i].appName<<" - Score: "<<heap[i].score<<endl;
        }
    }
};
int calculateScore(int duration, int transitions)
{
    int score=(2*duration)+(3*transitions);
    if(score>100)
    {
        score=100;
    }
    return score;
}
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
    appinfo app4;
    app4.name="Instagram";
    app4.category="Social Media";
    app4.distracting=true;
    app4.timelimit=15;
    appinfo app5;
    app5.name="WhatsApp";
    app5.category="Social Media";
    app5.distracting=true;
    app5.timelimit=25;
    appinfo app6;
    app6.name="Teams";
    app6.category="Productivity";
    app6.distracting=false;
    app6.timelimit=60;
    appinfo app7;
    app7.name="Netflix";
    app7.category="Entertainment";
    app7.distracting=true;
    app7.timelimit=25;
    appinfo app8;
    app8.name="Temple Run";
    app8.category="Entertainment";
    app8.distracting=true;
    app8.timelimit=10;
    myTable.insertApp(app1);
    myTable.insertApp(app2);
    myTable.insertApp(app3);
    myTable.insertApp(app4);
    myTable.insertApp(app5);
    myTable.insertApp(app6);
    myTable.insertApp(app7);
    myTable.insertApp(app8);
    myTable.displayApps();
    cout<<endl<<endl;
    activityHistory history;
    int duration;
    int warningCount=0;
    appGraph graph;
    maxHeap myHeap;
    string appName;
    string previousApp="";
    while(true)
    {
        cout<<"Enter app name (or Stop to Finish): ";
        getline(cin,appName);
        if(appName=="Stop")
        {
            break;
        }
        appinfo* result=myTable.searchApp(appName);
        if(result!=nullptr)
        {
            cout<<"App Found!"<<endl;
            cout<<"Category: "<<result->category<<endl;
            cout<<"Distracting: "<<result->distracting<<endl;
            cout<<"Time Limit: "<<result->timelimit<<" minutes"<<endl;
            cout<<"Enter usage duration: ";
            cin>>duration;
            cin.ignore();
            history.addActivity(result->name,result->category,duration);
            if(duration>result->timelimit)
            {
                warningCount++;
                cout<<"WARNING!! Time Limit Exceeded!"<<endl;
                cout<<"Exceeded by "<<duration-result->timelimit<<" mins"<<endl;
            }
            else
            {
                cout<<"You are within your time limit."<<endl;
            }
            if(previousApp!="")
            {
                graph.addTransition(previousApp,appName);
            }
            previousApp=appName;
        }
        else
        {
            cout<<"App Not Found!"<<endl;
        }
    }
    cout<<endl;
    cout<<"Activity History:"<<endl;
    history.displayHistory();
    cout<<endl;
    cout<<"App Transition Graph: "<<endl;
    graph.displayGraph();
    cout<<endl;
    cout<<"Distraction Scores:"<<endl;
    for(int i=0; i<8; i++)
    {
        string name;
    if(i==0)
    {
        name="Facebook";
    }
    else if (i==1)
    {
        name="YouTube";
    }
    else if (i==2)
    {
        name="Notes";
    }
    else if (i==3)
    {
        name="Instagram";
    }
    else if (i==4)
    {
        name="WhatsApp";
    }
    else if (i==5)
    {
        name="Teams";
    }
    else if (i==6)
    {
        name="Netflix";
    }
    else if (i==7)
    {
        name="Temple Run";
    }
    appinfo* result=myTable.searchApp(name);

    if(result->distracting==true)
    {
        int total=history.totalDuration(name);
        int transitions=graph.totalTransitions(name);

        int score=calculateScore(total,transitions);

        if(total>0)
        {
            cout<<name<<" - Score: "<<score<<endl;
            myHeap.insert(name,score);
        }
    }
}
cout<<endl;
cout<<"Distraction Max Heap:"<<endl;
myHeap.displayHeap();
cout<<endl<<endl;
cout<<"Session Summary:"<<endl;
cout<<"Total Sessions: "<<history.totalSessions()<<endl;
cout<<"Total Usage Time: "<<history.totalUsageTime()<<" mins"<<endl;
cout<<"Time Limit Warnings: "<<warningCount<<endl;

    return 0;
}
cout<<endl;
cout<<"Distraction Ranking:"<<endl;
myHeap.displayHeap();
    return 0;
}
