
tasks = [] # قائمة المهام

while True:
    print("\n--- قائمة المهام ---")
    print("1. إضافة مهمة")
    print("2. عرض المهام")
    print("3. حذف مهمة")
    print("4. خروج")
    
    choice = input("اختر رقم العملية: ")

    if choice == "1": 
        task = input("ما المهمة التي تريد إضافتها؟ ")
        tasks.append(task)
        print("تمت الإضافة بنجاح ✅")
        
    elif choice == "2": 
        print("\n--- مهامك الحالية ---")
        if not tasks: # حركة إضافية لو القائمة فاضية
            print("القائمة فاضية، استمتع بوقتك! 😎")
        for i, t in enumerate(tasks, 1): 
            print(f"{i}. {t}")
            
    elif choice == "3":
        try: 
            delete_num = int(input("أدخل رقم المهمة التي ترغب بحذفها؟ "))
            tasks.pop(delete_num - 1)
            print("تم حذف المهمة بنجاح 🗑️")
        except: 
            print("خطأ! لا توجد مهمة بهذا الرقم أو الإدخال غير صحيح 🤦‍♂️")
            
    elif choice == "4":
        print("وداعاً 👋 نراك قريباً يا بطل")
        break
        
    else:
        print("عذراً، الإدخال غير صحيح! حاول مرة ثانية 🧐")
