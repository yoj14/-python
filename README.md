import random
import  tkinter as tk

s = list()

def add1 ():
    num1 = int(label1.get())
    s.append(num1)
    label1.delete(0, 'end')
def add2 ():
    random_item = random.choice(s)
    print(random_item)
    label2.delete(0, 'end')
    label2.insert( 0, random_item)

root = tk.Tk()
root.title('рамдонайзер')
root.geometry('290x270')

vvedenie1 = tk.Label(text = 'это приложение выводит случайное значение из ')
vvedenie1.place(x = 10, y = 10)
vvedenie2 = tk.Label(text = 'тех вариатнов что вы ввели')
vvedenie2.place(x = 65, y = 25)

text1 = tk.Label(text = 'введите вариант: ')
text1.place(x = 90, y = 50)
label1 = tk.Entry(width = 17)
label1.place(x = 85, y = 70)

batton1 = tk.Button(width=14, height=2, text='добавить', command=add1)
batton1.place(x = 84, y = 95)
batton2 = tk.Button(width=14, height=2, text='кончились', command=add2)
batton2.place(x = 84, y = 140)

text2 = tk.Label(text = 'случайный вариант: ')
text2.place(x = 80, y = 190)
label2 = tk.Entry(width = 17)
label2.place(x = 85, y = 210)

root.mainloop()
