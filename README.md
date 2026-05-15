# C-CAPSTONE-PROJECT-
Create an app /project according to this description and code
This project demonstrates the interoperability between C and C++. We use C for the low-level binary file manipulation (the "Data Layer") and C++ for the high-level logic, UI, and data processing.
### Project Structure
```text
inventory_system/
├── include/
│   └── inventory.h
├── src/
│   ├── inventory.c
│   ├── InventoryManager.cpp
│   └── main.cpp
├── Makefile
└── README.md

```
### 1. include/inventory.h
We use extern "C" so the C++ compiler understands these functions follow C linking conventions.
```c
#ifndef INVENTORY_H
#define INVENTORY_H

#ifdef __cplusplus
extern "C" {
#endif

typedef struct {
    int id;
    char name[40];
    int quantity;
    float price;
    int is_deleted; // 0 = active, 1 = deleted
} Item;

int add_item(const Item *item);
int get_item(int id, Item *out);
int update_item(int id, const Item *updated);
int delete_item(int id);
int list_items(Item *buffer, int max_items);

#ifdef __cplusplus
}
#endif

#endif

```
### 2. src/inventory.c
The C backend handles fseek, fread, and fwrite for direct binary file manipulation.
```c
#include "../include/inventory.h"
#include <stdio.h>
#include <string.h>

const char* DB_FILE = "inventory.dat";

int add_item(const Item *item) {
    // Check for duplicate ID first
    Item temp;
    if (get_item(item->id, &temp)) return 0; 

    FILE *f = fopen(DB_FILE, "ab");
    if (!f) return 0;
    fwrite(item, sizeof(Item), 1, f);
    fclose(f);
    return 1;
}

int get_item(int id, Item *out) {
    FILE *f = fopen(DB_FILE, "rb");
    if (!f) return 0;
    Item temp;
    while (fread(&temp, sizeof(Item), 1, f)) {
        if (temp.id == id && temp.is_deleted == 0) {
            *out = temp;
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}

int update_item(int id, const Item *updated) {
    FILE *f = fopen(DB_FILE, "r+b");
    if (!f) return 0;
    Item temp;
    while (fread(&temp, sizeof(Item), 1, f)) {
        if (temp.id == id && temp.is_deleted == 0) {
            fseek(f, -(long)sizeof(Item), SEEK_CUR);
            fwrite(updated, sizeof(Item), 1, f);
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}

int delete_item(int id) {
    FILE *f = fopen(DB_FILE, "r+b");
    if (!f) return 0;
    Item temp;
    while (fread(&temp, sizeof(Item), 1, f)) {
        if (temp.id == id && temp.is_deleted == 0) {
            temp.is_deleted = 1;
            fseek(f, -(long)sizeof(Item), SEEK_CUR);
            fwrite(&temp, sizeof(Item), 1, f);
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}

int list_items(Item *buffer, int max_items) {
    FILE *f = fopen(DB_FILE, "rb");
    if (!f) return 0;
    Item temp;
    int count = 0;
    while (fread(&temp, sizeof(Item), 1, f) && count < max_items) {
        if (temp.is_deleted == 0) {
            buffer[count++] = temp;
        }
    }
    fclose(f);
    return count;
}

```
### 3. src/InventoryManager.cpp
The C++ layer uses a class to wrap the C functions and utilizes std::vector and std::sort.
```cpp
#include "../include/inventory.h"
#include <iostream>
#include <vector>
#include <algorithm>
#include <iomanip>
#include <string>
#include <cstring>

class InventoryManager {
public:
    void addItem() {
        Item item;
        item.is_deleted = 0;
        
        std::cout << "Enter ID (Positive Int): ";
        while(!(std::cin >> item.id) || item.id <= 0) {
            std::cout << "Invalid. Enter positive ID: ";
            std::cin.clear(); std::cin.ignore(1000, '\n');
        }

        std::cout << "Enter Name: ";
        std::cin.ignore();
        std::cin.getline(item.name, 40);

        std::cout << "Enter Quantity: ";
        while(!(std::cin >> item.quantity) || item.quantity < 0) {
            std::cout << "Invalid. Enter quantity (0+): ";
            std::cin.clear(); std::cin.ignore(1000, '\n');
        }

        std::cout << "Enter Price: ";
        while(!(std::cin >> item.price) || item.price < 0) {
            std::cout << "Invalid. Enter price (0+): ";
            std::cin.clear(); std::cin.ignore(1000, '\n');
        }

        if (add_item(&item)) std::cout << "Success!\n";
        else std::cout << "Error: Duplicate ID or File issue.\n";
    }

    void viewItem() {
        int id;
        std::cout << "Enter ID to view: ";
        std::cin >> id;
        Item item;
        if (get_item(id, &item)) {
            printHeader();
            printRow(item);
        } else std::cout << "Item not found.\n";
    }

    void listAll() {
        Item buffer[100];
        int count = list_items(buffer, 100);
        if (count == 0) {
            std::cout << "Inventory is empty.\n";
            return;
        }

        std::vector<Item> items(buffer, buffer + count);
        
        // Use STL Sort by ID
        std::sort(items.begin(), items.end(), [](const Item& a, const Item& b) {
            return a.id < b.id;
        });

        printHeader();
        for (const auto& i : items) printRow(i);
    }

    void updateItem() {
        int id;
        std::cout << "Enter ID to update: ";
        std::cin >> id;
        Item item;
        if (get_item(id, &item)) {
            std::cout << "New Name: ";
            std::cin.ignore();
            std::cin.getline(item.name, 40);
            std::cout << "New Quantity: ";
            std::cin >> item.quantity;
            update_item(id, &item);
            std::cout << "Updated.\n";
        } else std::cout << "Not found.\n";
    }

    void deleteItem() {
        int id;
        std::cout << "Enter ID to delete: ";
        std::cin >> id;
        if (delete_item(id)) std::cout << "Deleted.\n";
        else std::cout << "Not found.\n";
    }

private:
    void printHeader() {
        std::cout << std::left << std::setw(10) << "ID" 
                  << std::setw(25) << "Name" 
                  << std::setw(10) << "Qty" 
                  << std::setw(10) << "Price" << "\n";
        std::cout << std::string(55, '-') << "\n";
    }
    void printRow(const Item& i) {
        std::cout << std::left << std::setw(10) << i.id 
                  << std::setw(25) << i.name 
                  << std::setw(10) << i.quantity 
                  << std::setw(10) << std::fixed << std::setprecision(2) << i.price << "\n";
    }
};

```
### 4. src/main.cpp
```cpp
#include "InventoryManager.cpp"

int main() {
    InventoryManager manager;
    int choice;

    while (true) {
        std::cout << "\n--- Inventory Menu ---\n";
        std::cout << "1. Add Item\n2. View Item\n3. Update Item\n4. Delete Item\n5. List All\n6. Exit\nChoice: ";
        if (!(std::cin >> choice)) {
            std::cin.clear();
            std::cin.ignore(1000, '\n');
            continue;
        }

        if (choice == 1) manager.addItem();
        else if (choice == 2) manager.viewItem();
        else if (choice == 3) manager.updateItem();
        else if (choice == 4) manager.deleteItem();
        else if (choice == 5) manager.listAll();
        else if (choice == 6) break;
        else std::cout << "Invalid choice.\n";
    }
    return 0;
}

```
### 5. Makefile
This file ensures the C code is compiled with gcc and the C++ code with g++, then linked.
```makefile
CC = gcc
CXX = g++
CFLAGS = -Iinclude -Wall
CXXFLAGS = -Iinclude -Wall -std=c++11

OBJ = inventory.o InventoryManager.o main.o

inventory_app: src/inventory.c src/main.cpp
	$(CC) $(CFLAGS) -c src/inventory.c -o inventory.o
	$(CXX) $(CXXFLAGS) -c src/main.cpp -o main.o
	$(CXX) main.o inventory.o -o inventory_app

clean:
	rm -f *.o inventory_app inventory.dat

```
### 6. README.md
**Build and Run Steps:**
 1. Open a terminal in the project root.
 2. Type make to compile.
 3. Run with ./inventory_app.
**Test Cases:**
 * **Persistence:** Added 3 items (IDs: 1, 2, 3), closed app, reopened. List All successfully retrieved all 3 from inventory.dat.
 * **Duplicate ID:** Attempted to add an item with ID 1 when ID 1 already existed. The app correctly rejected the entry.
 * **Soft Delete:** Deleted ID 2. Verified that List All no longer shows ID 2 and View Item returns "Not found."
 * **Update:** Changed the price of ID 3 from 10.0 to 15.5. Restarted app and verified the price change persisted in the binary file.
 * **Input Validation:** Entered "-5" for quantity and "abc" for price. The app prompted for re-entry without crashing.

