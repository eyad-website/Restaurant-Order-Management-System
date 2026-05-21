#include <iostream>
#include <vector>
using namespace std;
class IDisplayable {
public:
	virtual void display() = 0;
};
class IOrdertime {
public:
	virtual void Ordertime() = 0;
};
class Person : public IDisplayable {
protected:
	string email;
	int age;
	string pn;
public:
	Person() {}
	Person(int a, string p, string e) : age(a), pn(p), email(e) {}
	virtual void display() = 0;
	void Displaybase() {
		cout << "age : " << age << endl;
		cout << "phone number : " << pn << endl;
		cout << "---------------------------------------" << endl;
	}
};
class Chef : public Person {
private:
	int chef_id;
	vector<string>Specialty;
public:
	Chef() {}
	Chef(int id, int a, string e, string p) : chef_id(id), Person(a, p, e) {}
	void AddSpecialty(string s) {
		Specialty.push_back(s);
	}
	void display()override {
		Displaybase();
		cout << "chef id : " << chef_id << endl;
		for (int i = 0;i < Specialty.size();i++) {
			cout << "Specialty : " << Specialty[i] << endl;
		}
		cout << "--------------------------------" << endl;
	}
};
class MenuItem : public IDisplayable {
private:
	int item_id;
	string item_name;
	double price;
public:
	MenuItem() {}
	MenuItem(int id, string nam, double p) {
		item_id = id;
		item_name = nam;
		if (p <= 0) {
			throw underflow_error("the price is under 0 ");
		}
		else
			price = p;
	}
	double Getprice() {
		return price;
	}
	void display() {
		cout << "item id : " << item_id << endl;
		cout << "item_name : " << item_name << endl;
		cout << "the price : " << price << endl;
		cout << "--------------------------------" << endl;
	}
};
enum OrderStatus {
	Received,
	Preparing,
	Ready,
	Served,
	Cancelled
};
class Order : public IDisplayable, public IOrdertime {
private:
	int Orderid;
	double Totalprice;
	int Orderdate;
	Chef* c1;
	vector<MenuItem>mi;
	OrderStatus od1;
public:
	Order() {}
	Order(int id, int date, Chef* c, OrderStatus s) : Orderid(id), Orderdate(date), c1(c), od1(s), Totalprice(0) {}
	double Gettotalprice() {
		return Totalprice;
	}
	void Additem(MenuItem it1) {
		mi.push_back(it1);
		Totalprice += it1.Getprice();
	}
	
	void Removeitem() {
		Totalprice -= mi.back().Getprice();
		mi.pop_back();
	}
	void Ordertime()override {
		cout << "date : " << Orderdate << endl;
	}
	void display()override {
		c1->display();
		for (int i = 0;i < mi.size();i++) {
			mi[i].display();
		}
		cout << "total price : " << Totalprice << endl;
	}
};
template<class T>
class CircularQueue {
private:
	static const int MAX_SIZE = 100;
	T arr[MAX_SIZE];
	int Front;
	int Rear;
	int count;
	int capacity;

public:
	// Constructor
	CircularQueue(int size) {
		if (size <= 0 || size > MAX_SIZE)
			throw length_error("Invalid size");

		capacity = size;
		Front = 0;
		Rear = -1; // so first enqueue moves it to 0
		count = 0;
	}

	T at(int i) {
		return arr[i];
	}

	bool IsEmpty() {
		return count == 0;
	}

	bool IsFull() {
		return count == capacity;
	}

	// Enqueue (Circular)
	void Enqueue(T item) {
		if (IsFull())
			throw overflow_error("Queue is full");

		Rear = (Rear + 1) % capacity;
		arr[Rear] = item;
		count++;
	}

	// Dequeue (Circular)
	T Dequeue() {
		if (IsEmpty())
			throw underflow_error("Queue is empty");

		T value = arr[Front];
		Front = (Front + 1) % capacity;
		count--;

		return value;
	}

	int Size() {
		return count;
	}

	void PrintQueue() {
		if (IsEmpty()) {
			cout << "Queue is empty" << endl;
			return;
		}

		cout << "Queue elements: ";

		int index = Front;

		for (int i = 0; i < count; i++) {
			arr[index].display();
			index = (index + 1) % capacity;
		}

		cout << endl;
	}
};
int main() {

	Chef c1(65, 16, "chef1@gmail.com", "011111");
	c1.AddSpecialty("salta");

	Chef c2(76, 18, "chef2@gmail.com", "010222");
	c2.AddSpecialty("milk");


	MenuItem m1, m2, m3, m4;

	try {
		m1 = MenuItem(1, "Pizza", 150);
		m2 = MenuItem(2, "Burger", 120);
		m3 = MenuItem(3, "Pasta", 100);

		m4 = MenuItem(4, "Invalid Item", -50);
	}
	catch (exception& e) {
		cout << "Exception: " << e.what() << endl;
	}


	Order o1(101, 20260517, &c1, Preparing);
	Order o2(102, 20260517, &c2, Ready);
	Order o3(103, 20260517, &c1, Received);


	o1.Additem(m1);
	o1.Additem(m2);

	o2.Additem(m3);

	o3.Additem(m1);
	o3.Additem(m2);
	o3.Removeitem();


	CircularQueue<Order> q(10);

	q.Enqueue(o1);
	q.Enqueue(o2);
	q.Enqueue(o3);


	q.PrintQueue();

	return 0;
}
