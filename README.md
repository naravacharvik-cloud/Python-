# Python-
a = [10,20,30,40]
b = [85,95]

print(a)

a.append(50)               #1) Append
print(a)

a.extend([60,70,80])       #2) Extend
print(a)

a.insert(4,45)             #3) Insert
print(a)

a.remove(80)               #4) Remove
print(a)

a.pop(4)                   #5) Pop
print(a)

print(a[2:5])              #6) Slice
print(a[2:])
print(a[:5])
print(a[:])

#does not modify original list
print(a[::-1])
print(a)

#modifies original list
a.reverse()                #7) Reverse
print(a)

print(len(a))              #8) Len

print(min(a))              #9) Max and Min in list
print(max(a))

print(a.count(20))         #10) Count

print(a + b)               #11) Concatenate
print(a)

print(b*2)                 #12) Repetition

print(a.index(30))         #13) Index

a.sort()                   #14) Sort
print(a)

a.sort(reverse=True)
print(a)

a.clear()                  #15) Clear
print(a)
