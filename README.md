# VMap
import tkinter as tk

# --- Updated Campus Data with AC, Area, Smart Board, Mentors, and PCs adjustments ---
campus = {
    "Block A ": {
        "Floor": {
            "Office": {"AC": "Yes", "Smart Board": "No", "PCs": 3, "Area": "400 sq.ft"},
            "Chess Area": {"AC": "No", "Smart Board": "No", "PCs": 0, "Area": "300 sq.ft"},
            "Accounts Department": {"AC": "Yes", "Smart Board": "No", "PCs": 4, "Area": "450 sq.ft"},
        }
    },
    "Block B - BIOMEDICAL Department": {
        "Floor 1": {
            "F101": {"AC": "Yes", "Smart Board": "Yes", "PCs": 5, "Area": "400 sq.ft"},
            "F102": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
            "F103": {"AC": "Yes", "Smart Board": "Yes", "PCs": 4, "Area": "420 sq.ft"},
        },
        "Floor 2": {
            "F201": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
            "F202": {"AC": "Yes", "Smart Board": "Yes", "PCs": 0, "Area": "450 sq.ft"},  # No PCs
            "F203": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
        },
        "Floor 3": {
            "F301": {"AC": "Yes", "Smart Board": "Yes", "PCs": 0, "Area": "420 sq.ft"},  # No PCs
            "F302": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
            "F303": {"AC": "Yes", "Smart Board": "No", "PCs": 3, "Area": "400 sq.ft"},
        },
    },
    "Block C ": {
        "Floor 1": {"Canteen": {"AC": "No", "Smart Board": "No", "Dining Tables": 30, "Pastry Shop": "Yes", "Area": "800 sq.ft"}},
        "Floor 2": {"V Lounge": {"AC": "No", "Smart Board": "No", "Dining Tables": 20, "Area": "500 sq.ft"}},
        "Floor 3": {
            "C301": {"AC": "Yes", "Smart Board": "Yes", "PCs": 3, "Area": "400 sq.ft"},
            "C302": {"AC": "Yes", "Smart Board": "No", "PCs": 1, "Area": "400 sq.ft"},
            "C303": {"AC": "Yes", "Smart Board": "Yes", "PCs": 2, "Area": "420 sq.ft"},
        },
    },
    "Block D - FE Department": {
        "Floor 1": {
            "FE Department": {"AC": "Yes", "Smart Board": "Yes", "PCs": 10, "Area": "500 sq.ft"},
            "Meeting Room": {"AC": "Yes", "Smart Board": "Yes", "PCs": 2, "Area": "350 sq.ft"},
            "D103": {"AC": "No", "Smart Board": "No", "PCs": 1, "Area": "300 sq.ft"},
        },
        "Floor 2": {
            "D201": {"AC": "Yes", "Smart Board": "No", "PCs": 2, "Area": "400 sq.ft"},
            "D202": {"AC": "Yes", "Smart Board": "Yes", "PCs": 3, "Area": "420 sq.ft"},
            "D203": {"AC": "Yes", "Smart Board": "No", "PCs": 1, "Area": "400 sq.ft"},
        },
    },
    "Block E - New Block": {
        "Labs": {
            "CC Lab": {"Computers": 50, "AC": "Yes", "Smart Board": "Yes", "Area": "600 sq.ft", "Mentor": "Prof. Manoj Suryawanshi"},
            "Apple Lab": {"MacBooks": 20, "AC": "Yes", "Smart Board": "Yes", "Area": "500 sq.ft", "Mentor": "Prof. Javed Patel"},
            "Library": {"Books": 200, "AC": "Yes", "Smart Board": "No", "Area": "800 sq.ft", "Mentor": "Librarian"},
            "EDC Lab": {"Resistors": 100, "Breadboards": 40, "PCBs": 16, "Capacitors": 30, "AC": "Yes", "Smart Board": "No", "Mentor": "Prof. Nisy Mathew", "Area": "600 sq.ft"},
            "ECA Lab": {"PCs": 20, "Hardware Setups": 20, "AC": "Yes", "Smart Board": "Yes", "Mentor": "Prof. Javed Patel", "Area": "500 sq.ft"},
        }
    },
    "Block F - EXCS Department": {
        "Floor 1": {
            "EXCS Department": {"AC": "Yes", "Smart Board": "Yes", "PCs": 6, "Area": "450 sq.ft"},
            "F102": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
        },
        "Floor 2": {
            "F201": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
            "F202": {"AC": "Yes", "Smart Board": "Yes", "PCs": 0, "Area": "420 sq.ft"},  # No PCs
            "F203": {"AC": "Yes", "Smart Board": "No", "PCs": 0, "Area": "400 sq.ft"},  # No PCs
        },
    },
    "Block M - COMPUTER Department": {
        "Floor 1": {"Placement Department": {"AC": "Yes", "Smart Board": "Yes", "PCs": 4, "Area": "400 sq.ft"}},
        "Floor 2": {
            "M201": {"AC": "Yes", "Smart Board": "Yes", "PCs": 3, "Area": "400 sq.ft"},
            "AI Lab": {"AC": "Yes", "Smart Board": "Yes", "PCs": 20, "Area": "650 sq.ft", "Mentor": "Dr. Sheetal Patil"},
            "M203": {"AC": "Yes", "Smart Board": "No", "PCs": 2, "Area": "400 sq.ft"},
        },
        "Floor 3": {
            "Computer Department": {"AC": "Yes", "Smart Board": "Yes", "PCs": 30, "Area": "700 sq.ft"},
            "M302": {"AC": "Yes", "Smart Board": "Yes", "PCs": 4, "Area": "400 sq.ft"},
        },
    },
    "Basement": {
        "Labs": {
            "L05 - Python & DS Lab": {"Computers": 40, "AC": "Yes", "Smart Board": "Yes", "Mentor": "Prof. Manoj Suryawanshi / Dr. Sheetal Patil", "Area": "650 sq.ft"},
            "L14 - EDC Lab": {"Resistors": 100, "Breadboards": 40, "PCBs": 16, "Capacitors": 30, "AC": "Yes", "Smart Board": "No", "Mentor": "Prof. Nisy Mathew", "Area": "600 sq.ft"},
            "ECA Lab": {"PCs": 20, "Hardware Setups": 20, "AC": "Yes", "Smart Board": "Yes", "Mentor": "Prof. Javed Patel", "Area": "500 sq.ft"},
            "Physics & Chemistry Lab": {"Chemicals": 20, "Hardware Ports": 20, "AC": "Yes", "Smart Board": "Yes", "Mentor": "Prof. Nilima Main / Prof. Nilesh Deokar", "Area": "600 sq.ft"},
        }
    }
}

# --- Functions for V-MAP ---
def show_block(block_name):
    block_window = tk.Toplevel(root)
    block_window.title(block_name)
    tk.Label(block_window, text=block_name, font=("Arial", 16, "bold")).pack(pady=10)

    if "Labs" in campus[block_name]:
        for lab in campus[block_name]["Labs"]:
            tk.Button(
                block_window,
                text=lab,
                width=25,
                height=2,
                bg="#00a36c",
                fg="white",
                command=lambda l=lab: show_lab_details(block_name, l)
            ).pack(pady=5)
    else:
        for floor in campus[block_name]:
            tk.Button(
                block_window,
                text=floor,
                width=20,
                height=2,
                command=lambda f=floor, b=block_name: show_rooms(b, f)
            ).pack(pady=5)

    tk.Button(block_window, text="Back", command=block_window.destroy).pack(pady=10)

def show_rooms(block_name, floor_name):
    room_window = tk.Toplevel(root)
    room_window.title(f"{block_name} - {floor_name}")
    tk.Label(room_window, text=f"{block_name} → {floor_name}", font=("Arial", 14, "bold")).pack(pady=10)

    rooms = campus[block_name][floor_name]
    for room in rooms:
        tk.Button(
            room_window,
            text=room,
            font=("Arial", 12),
            width=25,
            command=lambda r=room: show_room_details(block_name, floor_name, r)
        ).pack(pady=5)

    tk.Button(room_window, text="Back", command=room_window.destroy).pack(pady=10)

def show_room_details(block_name, floor_name, room_name):
    detail_window = tk.Toplevel(root)
    detail_window.title(room_name)
    tk.Label(detail_window, text=f"{block_name} → {floor_name} → {room_name}", font=("Arial", 14, "bold")).pack(pady=10)

    details = campus[block_name][floor_name][room_name]
    for key, value in details.items():
        tk.Label(detail_window, text=f"{key}: {value}", font=("Arial", 12)).pack(pady=3)

    tk.Button(detail_window, text="Back", command=detail_window.destroy).pack(pady=10)

def show_lab_details(block_name, lab_name):
    lab_window = tk.Toplevel(root)
    lab_window.title(lab_name)
    tk.Label(lab_window, text=f"{block_name} → {lab_name}", font=("Arial", 14, "bold")).pack(pady=10)

    details = campus[block_name]["Labs"][lab_name]
    for key, value in details.items():
        tk.Label(lab_window, text=f"{key}: {value}", font=("Arial", 12)).pack(pady=3)

    tk.Button(lab_window, text="Back", command=lab_window.destroy).pack(pady=10)

# --- Main ---
root = tk.Tk()
root.withdraw()
root.title("Campus V-MAP")
root.geometry("900x600")

def show_welcome_page():
    welcome_window = tk.Toplevel(root)
    welcome_window.title("Welcome Page")
    welcome_window.geometry("900x600")
    welcome_window.configure(bg="#dbeafe")

    tk.Label(
        welcome_window,
        text="WELCOME TO VIDYALANKAR INSTITUTE OF TECHNOLOGY",
        font=("Arial", 20, "bold"),
        bg="#dbeafe",
        fg="#003366"
    ).pack(pady=80)

    tk.Button(
        welcome_window,
        text="View Campus Map",
        width=20,
        height=2,
        bg="#007acc",
        fg="white",
        font=("Arial", 12, "bold"),
        command=lambda: [welcome_window.destroy(), show_main_map()]
    ).pack(pady=20)

    tk.Button(
        welcome_window,
        text="Exit",
        width=20,
        height=2,
        bg="red",
        fg="white",
        font=("Arial", 12, "bold"),
        command=root.destroy
    ).pack(pady=20)

def show_main_map():
    main_window = tk.Toplevel(root)
    main_window.title("Campus V-MAP")
    main_window.geometry("900x600")
    main_window.configure(bg="#f5f5f5")

    tk.Label(main_window, text="Campus V-MAP", font=("Arial", 20, "bold"), bg="#f5f5f5").pack(pady=20)

    button_frame = tk.Frame(main_window, bg="#f5f5f5")
    button_frame.pack(pady=10)

    blocks = list(campus.keys())
    for i, block in enumerate(blocks):
        r, c = divmod(i, 3)
        tk.Button(
            button_frame,
            text=block,
            width=25,
            height=2,
            bg="#007acc",
            fg="white",
            command=lambda b=block: show_block(b)
        ).grid(row=r, column=c, padx=10, pady=10)

    tk.Button(main_window, text="Back", command=main_window.destroy, bg="#555", fg="white", width=20).pack(pady=20)

    tk.Label(main_window, text="Prepared by Arya Nalavade, Niyati More, Bhavika Yashwantrao", font=("Arial", 12, "italic"), bg="#f5f5f5", fg="#555555").pack(side="bottom", pady=10)

show_welcome_page()
root.mainloop()
