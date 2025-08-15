contacts = {}
def view_contacts():
    if not contacts:
        print("\nNo contacts found.")
    else:
        for name, details in contacts.items():
            print(f"\nName: {name}")
            print(f"Phone: {details['phone']}")
            print(f"Email: {details['email']}")
            print(f"Address: {details['address']}")
while True:
    print("\n--- CONTACT BOOK ---")
    print("1. Add Contact")
    print("2. View Contacts")
    print("3. Search Contact")
    print("4. Update Contact")
    print("5. Delete Contact")
    print("6. Exit")
    choice = input("Enter choice: ")
    if choice == "1":
        name = input("Name: ")
        phone = input("Phone: ")
        email = input("Email: ")
        address = input("Address: ")
        contacts[name] = {"phone": phone, "email": email, "address": address}
        print("Contact added!")
    elif choice == "2":
        view_contacts()
    elif choice == "3":
        search_name = input("Enter name to search: ")
        if search_name in contacts:
            print(contacts[search_name])
        else:
            print("Contact not found.")
    elif choice == "4":
        name = input("Enter name to update: ")
        if name in contacts:
            phone = input("New Phone: ")
            email = input("New Email: ")
            address = input("New Address: ")
            contacts[name] = {"phone": phone, "email": email, "address": address}
            print("Contact updated!")
        else:
            print("Contact not found.")
    elif choice == "5":
        name = input("Enter name to delete: ")
        if name in contacts:
            del contacts[name]
            print("Contact deleted!")
        else:
            print("Contact not found.")
    elif choice == "6":
        break
    else:
        print("Invalid choice.")
