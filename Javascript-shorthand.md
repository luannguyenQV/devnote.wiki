# 1. If
`if (a === 1) { b = 2 } else { b = 4 }`  
is equal:  
`b = a === 1 ? 2 : 4`

# 2. Object
`const a = 'ax'  
const b = 'bx'  
const obj[a] = 1  
const obj[b] = 2`    
is equal:  
`const a = "ax"  
const b = "bx"  
const obj = {  
 [a]: 1,  
 [b]: 2  
}`  

