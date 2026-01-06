# compute-the-number-of-characters-words-and-lines-in-a-file.
f = open('D:/a.txt', 'r')

char = 0
wc = 0
lc = 0

for line in f:
    lc += 1                   # count lines
    wc += len(line.split())   # count words

    for ch in line:
        char += 1             # count characters

f.close()

print("The no.of chars is %d" % char)
print("The no.of words is %d" % wc)
print("The no.of lines is %d" % lc)
