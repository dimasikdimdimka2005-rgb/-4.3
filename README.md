import tkinter as tk

root = tk.Tk()
root.title("Обчислення виразу")
root.geometry("350x250")

label_a = tk.Label(root, text="Введіть a:")
label_a.pack()

entry_a = tk.Entry(root)
entry_a.pack()

label_b = tk.Label(root, text="Введіть b:")
label_b.pack()

entry_b = tk.Entry(root)
entry_b.pack()

label_result = tk.Label(root, text="Результат:")
label_result.pack()

entry_result = tk.Entry(root)
entry_result.pack()

def calculate():
    a = float(entry_a.get())
    b = float(entry_b.get())
    y = a * (4 * b - a)
    entry_result.delete(0, tk.END)
    entry_result.insert(0, str(y))

button = tk.Button(root, text="Обчислити", command=calculate)
button.pack(pady=10)

root.mainloop()
