# Caesar-cipher-program

nam = input("Enter yor name to encrypt = ")
key = int(input("Enter key number = "))
lst =['A','B','C','D','E','F','G','H','I','J','K','L','M','N','O','P','Q','R','S','T','U','V','W','X','Y','Z']
result = " "
nam = nam.strip()
for i in nam.upper():
    if i in lst:
        pos = lst.index(i)
        new_pos = (pos+key)%26
        result = result + lst[new_pos]
    else:
        result = result + i
print("Encrypted text = ",result)
