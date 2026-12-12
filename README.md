def  linear_search(arr, target):
    pos = -1
    for i in range(len(arr)):
        if arr[i] == target:
            globals()['pos'] = i
            return True
    return False

arr = list(map(int, input().split()))
target = int(input())

if linear_search(arr, target):
    print("Element found at: ",pos)
else:
    print("Not found")    
