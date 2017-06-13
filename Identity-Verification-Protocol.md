# Identity Verification 

In this page, I would like to generally overview how our system works and give a detailed explanation on a mathematics behind. Also, I would like to explain the rationale behind such implementation.

# Goal of the system

The basic goal of the system is that given the public key of the user, we want to verify that public key corresponds to what the public key owner claims. For example, suppose **Alice** holds public key _123abc_ and claims "Hey my name is Alice! Nice to meet you". Then, **Bob** wants to know whether that public key actually corresponds to the name Alice. Bob might ask "Hey 123abc! Are you Alice?". 

Then, if the owner of the public key '123abc' is actually real Alice and Alice wants to respond Bob's request, then she might say "Yes! 123abc is Alice". Otherwise if either Alice does not wants to respond Bob's request or the owner of 123abc is not Alice, then Bob will not get a confirming response. 

Here is the important features of the system.

*  Every conversation between Bob and Alice must be kept secret between Bob and Alice. 
*  However, the response from Alice must be verifiable by everyone. That means, people are able to know whether Alice said Yes or No to Bob. Of course, because what Bob has asked to Alice is not opened, people will not be able to guess based on the result of the response. 
*  Alice can say Yes only if when Bob asked "Are you Alice?" to Alice. That means, if Bob made a wrongful request to Charlie asking "Are you Alice?", then Charlie won't be able to say "Yes I am Alice!". 

# Idea

Below is the key idea that I used to create the entire scheme. 

## Zero Knowledge Proof

[Zero knowledge proof](https://en.wikipedia.org/wiki/Zero-knowledge_proof) is a method by which one party (the prover) can prove to another party (the verifier) that a given statement is true, _without conveying any information apart from the fact that the statement is indeed true_.

The idea behind zero knowledge proof is pretty simple. Suppose there is a red ball and a blue ball. Alice wants to prove colorblind Bob that the colors of these two balls are different. You can try using some apparatus to digitize the color of the balls and show Bob that the numbers are different. But suspicious Bob would now believe it because he thinks that you might rigged the machine.

There is no correct answer for this question but here is what zero knowledge proof suggests. You give balls to Bob and tell him to hold balls in each hand. Suppose Bob holds red ball on his left hand and blue ball on his right hand. Then Alice turns around and asks Bob either switch or not switch the balls. Bob randomly decides to switch or not switch the ball. If Bob switches then the blue ball and red ball will be on left hand and right hand respectively. If Bob choose to not, then it will remain same.

Finally, Alice turns around, looks the ball and has to guess whether Bob has switched or not. If the color of the balls are different, then she will be able to guess 100% every time. However, if the color of the balls are same, then Alice has 50% of chance to guess correctly or not. 

Now, Bob repeats above scheme 100 times. If the color of the balls were different, then Alice could guess 100 times perfectly. However, if the colors were same, then the chance that she would have guessed 100 times correctly is (1/2)^100 = 7.8 * 10^(-31), basically zero. 

Though we cannot say that this is actual 'proof' that the colors of the balls are different. However practically speaking, we can be 100% convinced that the color of the balls are different. 

Note that Alice did not say any information about the color of the balls. Bob will not still able to know what the ball's color is. However, only information he can learn is that the color of the balls are different. 

## Diffie Hellman Key Exchange

[Diffie Hellman key exhange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange) is a protocol to securely create common secret between two people (can be extended to arbitrary number of people) in a public channel. The protocol is based on the computational complexity behind the discrete logarithm problem.

Discrete logarithm is somewhat similar to the log function that we usually use on a real number. The only difference is that we are dealing with in [multiplicative group of integers modulo n](https://en.wikipedia.org/wiki/Multiplicative_group_of_integers_modulo_n) not in real numbers. 

The term **Multiplicative group of integers modulo n** looks daunting but actually very simple concept. Think of the clock. In clock, every thing is based on the modulo 12. For example, 3 + 10 is 1 in clock. Also, 3 * 5 = 2 in clock. Hence the numbers exist in the multiplicative group of integers modulo 12 are {0,1,2,...,10,11}.

**Generators** are the elements of the multiplicative group that can generate the entire set by power of the generator (except 0). For example, let's think of the multiplicative group of 5. The elements in this group are {0,1,2,3,4}. Now let's see 1 can be the generator of this group. Obviously it is not because 1^1 = 1, 1^2 = 1, .... so that it won't be generate {2,3,4}. How about 2? 2^1 = 2, 2^2 = 4, 2^3 = 8 = 3, 2^4 = 1. Hence, 2 is able to generate every element of group by its powers. We can call 2 is the generator of the multiplicative group of mod 5. 

Now, here is the discrete logarithm comes. Given that 2 is the generator of the multiplicative group of mod 5, what is the exponent of 2 to make 1? The answer is 4 because 2^4 = 1. In other words, 4 is log of 1 base 2.

This was very simple task because the group we are dealing with is small. We only had to check 4 different numbers. However in a Diffie Hellman key exchange, the size of the group becomes super large, usually the size of 2^(2048), approximately 3.2 x 10^(616). Funny thing is that there is no known efficient algorithm to find such exponent in a computationally feasible time. All of the known algorithms run in exponential time. 

Diffie Hellman key exchange is based on this asymmetry of computational complexity. For a randomly chosen a, and a given generator g, [it is easy to calculate g^a](https://en.wikipedia.org/wiki/Modular_exponentiation). However, it is almost impossible to figure out what a is from g and g^a. 

Now, suppose Bob and Alice wants to share a some secret together through a public channel. Bob and Alice chooses which group they are going to work and the generators. Lets call them as G and g respectively. Then, Alice secretly chooses a and calculates g^a. Also Bob secretly chooses b and calculates g^b. They both exchange g^a and g^b through a public channel. Even if their communication is disclosed, people will not be able to now what a and b is because that is super hard discrete logarithm problem.

After seeing each others g^a and g^b, they can both calculate g^(ab). For example, because Alice know Bob's g^b and her secret a, she can calculate g^(ab) = (g^b)^a. Bob can do it in a same fashion.

Thus, both Alice and Bob know can share the same secret g^(ab). However, anyone else will not able to know what g^(ab) is because all they know is g^a and g^b. 

# Jaebum's Protocol

Though we are utilizing somewhat similar to the that of Bitcoin, the things we store is quite different. For Bitcoin's case, they store the transaction data in a block. However what we are storing in a block is not a transaction, but rather some kind of records of request and verifications. 

Therefore, from here I will refer transaction as record. 

## Data Record

This is a record that contains the information of the record owner. This record also provides keys so that the anyone who wants to request on this record must use that. Specifically, in a data record, the owner reveals following information : G, g, g^a. Anyone who wants to make a request on a data record must use those values of a record and possibly conduct a diffie hellman key exchange. 

Also in record block, one must reveal the h(M) + g^r, where h(M) is a hashed value of M and r remains secret to the record owner. Here is the core idea of the entire scheme. If Bob wants to verify whether this data record's identity corresponds to M, Bob can calculate g^r from revealed data h(M) + g^r and h(M) to get g^r. If the record owner knows what r is, then Bob can assure that the record owner matches to M. 

If some malicious record owner **Alice** wants to verify that she is M even if the registered identity is M', then she must come up with r such that h(M') + g^r' - h(M) = g^r. Assuming the computational difficulty of the discrete logarithm problem, she will not be able to come up with such r in a feasible time. 

The another important point is that what Bob is asking for is not the actual value of r. If Bob knows r, then he might expose r to other people and convince that this block's identity corresponds to M without the verification from the record owner. Hence, this is why we came up with the zero knowledge proof scheme. Here, the record owner does not release any information of what r is. Instead, he/she will can convince Bob that he/she knows the value of r in near 100%.

Therefore, to conduct a zero knowledge proof, the data record owner chooses k secrets - r_1, r_2, ... r_k and calculates g^(r_1), g^(r_2), ..., g^(r_k). The data record owner also must reveal those calculated powers in the data record. (The reason why we are generating such powers of r_i s are explained in the next section)

Summing up, following information is contained in the data record.

* G (The multiplicative group to be used for DH exchange. size ~ 2^2048)
* g (The primitive generator)
* g^a (The power of g with the secretly chosen a)
* X = h(M) + g^r (Sum of hash of identity and g^r with secretly chosen r)
* g^r_1, g^r_2, ..., g^r_k (The power of g with secretly chosen r_1, r_2, ..., r_k.)

## Request Record

Now suppose Bob wants to make a request whether the identity of this data record corresponds to what he think. Bob wants to know whether data record A corresponds to identity M. To encrypt message to make only the data record owner Alice can identify, he need to utilize DH key exchange scheme.

First, he comes up with secret b and calculates g^(ab) based on g^a in Alice's data record. Then he reveals g^b to let Alice to calculate g^(ab). Even though both g^a and g^b are revealed public chain, only Alice and Bob will able to know what g^(ab) is. 

Now Bob reads X from Alice's data record and calculates X - h(M). If X were h(M) + g^r, then X - h(M) would be g^r. If not, then it would be some bogus value. 

Since Bob should not reveal the actual value of g^r, he multiplies g^(g^(ab)) to it --> g^(g^(ab))(X - h(M)). 

Finally, here comes the zero knowledge proof. For each g^r_i, Bob randomly choose to ask either r_i or g^(ab) + r_i + r. If Alice knows the value of r, then she MUST be able to answer any of Bob's request quickly. However, if she does not know what r is, then she has 50% chance to answer the question correctly. Bob's request is encoded in sequence of 0 or 1. 0 means that he is asking for r_i and 1 means he is asking for g^(ab) + r_i + r. 

Note that in actual zero knowledge proof, Alice reveals r_i + r. The reason why chose to reveal g^(ab) + r_i + r is to prevent revealing g^r to the public.

For practical reasons, I suggest it will be enough to have k = 25 because possibility that Alice might forge her identity becomes 3 * 10^-8. But of course, if people want more secure verification, they can increase the value of K. 

Summing up, following information is contained in request record.

* g^b (b is secret to Bob)
* g^(g^(ab))(X - h(M))
* 010001..1  (Sequence of Bob's ZKP test)

## Answer Record

In answer record, if Alice wants to reject Bob's request, then she can create a record with random values. Then Bob's request will be shown as REJECTED since the values does not match. If she wants to verify Bob's request, then she must be able to suggest correct answers to Bob's request. 

Now finally, Alice reveals one of r_i or r_i + r + g^(ab), depending on Bob's request.

Anyone in the blockchain can verify whether Alice has rejected or approved Bob's request. For Alice to approve Bob's request, the following values must match.

* i th '0' in Bob's sequence :: g^(r_i) matches to one in Alice's Data record
* i th '1' in Bob's sequence :: g^(g^(ab) + r + r_i) == g^(r_i) * g^(g^(ab) + r). Here, g^(r_i) can be found in Alice's Data record and g^(g^(ab) + r) is found in Bob's request record. 

Summing up, following information is contained in Answer record.

* One of r_i or r_i + r + g^(ab) for i = 1, 2, ... K. Based on Bob's request. 