# My-firstimport tkinter as tk
from tkinter import messagebox

# In-memory storage for mobile data
mobile_data = {}

# Function to add new mobile data
def add_mobile_data():
    number = add_number_entry.get()
    location = location_entry.get()
    operator = operator_entry.get()
    status = status_entry.get()

    if len(number) != 10 or not number.isdigit():
        messagebox.showerror("Invalid Input", "Enter a valid 10-digit mobile number.")
        return

    if not location or not operator or not status:
        messagebox.showerror("Missing Info", "All fields must be filled to add data.")
        return

    mobile_data[number] = {
        "location": location,
        "operator": operator,
        "status": status
    }
    messagebox.showinfo("Success", f"Data added for {number}!")
    add_number_entry.delete(0, tk.END)
    location_entry.delete(0, tk.END)
    operator_entry.delete(0, tk.END)
    status_entry.delete(0, tk.END)

# Function to track a number
def track_number():
    number = track_entry.get()
    if len(number) != 10 or not number.isdigit():
        messagebox.showerror("Invalid Input", "Please enter a valid 10-digit mobile number.")
        return

    info = mobile_data.get(number)
    if info:
        location_label.config(text=f"Location: {info['location']}")
        operator_label.config(text=f"Operator: {info['operator']}")
        status_label.config(text=f"Status: {info['status']}")
    else:
        messagebox.showinfo("Not Found", "No data found for this number.")
        location_label.config(text="Location:")
        operator_label.config(text="Operator:")
        status_label.config(text="Status:")

# GUI setup
root = tk.Tk()
root.title("Mobile Tracking System")
root.geometry("500x500")
root.resizable(False, False)

# --- Add Mobile Data Section ---
tk.Label(root, text="Add Mobile Data", font=("Helvetica", 14, "bold")).pack(pady=10)

add_frame = tk.Frame(root)
add_frame.pack(pady=5)

tk.Label(add_frame, text="Number:").grid(row=0, column=0, padx=5, pady=2)
add_number_entry = tk.Entry(add_frame)
add_number_entry.grid(row=0, column=1, padx=5, pady=2)

tk.Label(add_frame, text="Location:").grid(row=1, column=0, padx=5, pady=2)
location_entry = tk.Entry(add_frame)
location_entry.grid(row=1, column=1, padx=5, pady=2)

tk.Label(add_frame, text="Operator:").grid(row=2, column=0, padx=5, pady=2)
operator_entry = tk.Entry(add_frame)
operator_entry.grid(row=2, column=1, padx=5, pady=2)

tk.Label(add_frame, text="Status:").grid(row=3, column=0, padx=5, pady=2)
status_entry = tk.Entry(add_frame)
status_entry.grid(row=3, column=1, padx=5, pady=2)

tk.Button(root, text="Add Mobile Data", command=add_mobile_data).pack(pady=10)

# --- Track Mobile Number Section ---
tk.Label(root, text="Track Mobile Number", font=("Helvetica", 14, "bold")).pack(pady=10)

track_entry = tk.Entry(root, width=30)
track_entry.pack(pady=5)
tk.Button(root, text="Track", command=track_number).pack()

location_label = tk.Label(root, text="Location:", font=("Arial", 12))
location_label.pack(pady=2)

operator_label = tk.Label(root, text="Operator:", font=("Arial", 12))
operator_label.pack(pady=2)

status_label = tk.Label(root, text="Status:", font=("Arial", 12))
status_label.pack(pady=2)

# Run the GUI
root.mainloop()
