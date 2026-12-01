#ifndef FULLNAME_H
#define FULLNAME_H

#include "TitleName.h"

class FullName : public TitleName {
private:
    char* honour;

public:
    FullName(const char* t, const char* f, char m, const char* l, const char* h);
    FullName(const FullName& obj);
    ~FullName();
    void setHonour(const char* h);
    void print() const;
};

#endif


#include <iostream>
#include "FullName.h"
using namespace std;

FullName::FullName(const char* t, const char* f, char m, const char* l, const char* h)
    : TitleName(t, f, m, l) {
    honour = new char[myLength(h) + 1];
    myCopy(honour, h);
}

FullName::FullName(const FullName& obj)
    : TitleName(obj) {
    honour = new char[myLength(obj.honour) + 1];
    myCopy(honour, obj.honour);
}

FullName::~FullName() {
    delete[] honour;
}


void FullName::setHonour(const char* h) {
    delete[] honour;
    honour = new char[myLength(h) + 1];
    myCopy(honour, h);
}


void FullName::print() const {
    TitleName::print();
    cout << " " << honour;
}


#include "FullName.h"
using namespace std;

int main(){
    FullName name1{"Mr","Certified",'F',"Programming", "Khan"};
    FullName name2 {name1};
    name2.setHonour("Chaudhary");
    name1.print();
    cout<<endl;
    name2.print();
    cout<<endl;
     return 0;
}


PROBLEM 2

#ifndef TITLENAME_H
#define TITLENAME_H

#include "Name.h"

class TitleName : public Name {
private:
    char* title;

    int mylength(char str);
    int mycopy(const char*,const char*);
public:
    TitleName(const char* t, const char* f, char m, const char* l);
    TitleName(const TitleName& obj);
    ~TitleName();
    void setTitle(const char* t);
    void print() const;
};

#endif

#include <iostream>
#include "TitleName.h"
using namespace std;

int myLength(const char* str) {
    int len = 0;
    while (str[len] != '\0') {
        len++;
    }
    return len;
}

void myCopy(char* dest, const char* src) {
    int i = 0;
    while (src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0';
}


TitleName::TitleName(const char* t, const char* f, char m, const char* l)
    : Name(f, m, l) {
    title = new char[myLength(t) + 1];
    myCopy(title, t);
}


TitleName::TitleName(const TitleName& obj)
    : Name(obj) {
    title = new char[myLength(obj.title) + 1];
    myCopy(title, obj.title);
}


TitleName::~TitleName() {
    delete[] title;
}


void TitleName::setTitle(const char* t) {
    delete[] title;
    title = new char[myLength(t) + 1];
    myCopy(title, t);
}


void TitleName::print() const {
    cout << title << " ";
    Name::print();
}


#include "TitleName.h"
using namespace std;

int main(){
    TitleName name1{"Mr","Certified",'F', "Programming";
    TitleName name2{Name1};
    name2.setTitle("Mrs");
    name1.print();
    cout<<endl;
    name2.print();
    cout<<endl;
     
    return 0;
}



PROBLEM 1 BELOW

#ifndef NAME_H
#define Name_H
using namespace std;

Class Name{
private:
char* FirstName{};
char MiddleName{};
char* LastName{};

int mylength(char * str);
void mycopy(char*, const char*)

 public:
 Name();
 Name(char* f,char m, char* l);
 Name(const Name&);
 ~Name();
 void print()const;

#endif
};



#include <iostream>
#include "Name.h"

using namespace std;


int myLength(const char* str) {
    int len = 0;
    while (str[len] != '\0') {
        len++;
    }
    return len;
}

void myCopy(char* dest, const char* src) {
    int i = 0;
    while (src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0'; 
}


Name::Name(const char* f, char m, const char* l) {
    firstName = new char[myLength(f) + 1];
    myCopy(firstName, f);

    middleName = m;

    lastName = new char[myLength(l) + 1];
    myCopy(lastName, l);
}


Name::Name(const Name& obj) {
    firstName = new char[myLength(obj.firstName) + 1];
    myCopy(firstName, obj.firstName);

    middleInitial = obj.middleInitial;

    lastName = new char[myLength(obj.lastName) + 1];
    myCopy(lastName, obj.lastName);
}


Name::~Name() {
    delete[] firstName;
    delete[] lastName;
}


// void Name::setFirstName(const char* f) {
//     delete[] firstName;
//     firstName = new char[myLength(first) + 1];
//     myCopy(firstName, f);
// }


void Name::print() const {
    cout << firstName << " " << middleInitial << ". " << lastName << endl;
}


#include "Name.h"
using namespace std;

int main(){
    Name name1{"object",'O',"Programming"};
    Name name2{name1};
    name2.print();
    cout<<endl;
    Name name3{ "certified",'F',"Programming"};
    name3.print();
    cout<<endl;
    name3=name2;
    name3.print();
    cout<<endl;
     
    return 0;
}



