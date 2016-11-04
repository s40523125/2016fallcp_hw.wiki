content = open("cpa.txt").read()

 #print(content)

result = content.splitlines()

num = 1

for g in result:

	print(num,g)

	num = num + 1

	print()
	
'''

for line in content.splitlines():

result.append(list(line.split(",")))

'''