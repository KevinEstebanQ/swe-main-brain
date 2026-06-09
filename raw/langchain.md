![[Pasted image 20260602152217.png]]

making a chaning, the prompt has the input variable it is expecting from the start if the chanin, specifies the output key of the value it generates for the next chain
![[Pasted image 20260602152344.png]]

second part of the chain has its template prompt with specified variable(same as output from starting chain) and createas a chain object with the k-v of next output

# calling overal chain
![[Pasted image 20260602152518.png]]

overall chain is a sequential chain with a list of the chains, an input var and the outputs of the chains, invoked like an usual langchain obj