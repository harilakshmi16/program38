items = input("input comma separated sequence of words:")
words=[word for word in items.split(",")]
print(",".join(sorted(list(set(words)))))
Output:
input comma separated sequence of words:a,n,g,e,l
a,e,g,l,n
