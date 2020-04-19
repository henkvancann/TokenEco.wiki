This is my detailed review of the book Token Economy, written by Shermin Voshmgir.

## General observation
It is a great book. Shermin did very well explaining the fundamental and complex issues in understandable wording. The list of remarks below might come across as criticism. But that is not the case. It is aimed at making the book even better than it already is.

My review treats the word _blockchain_ in its purest form. The bitcoin ecosystem brought about blockchain as one of its building blocks. To use that building block 'blockchain' in other ecosystems (private / permissioned) is perfectly fine. Because it is all open source. However readers should be aware that to set up and maintain a healthy decentralised open ecosystem is quite different than the implementation of a blockchain or the launch of a token.

So again, Shermin, applause for your book and now you know the context of the following remarks.

## Review
For the sake of brevity my review is directly formulated. Mind you, it is always my _opinion_ that the text could be improved. Even if I come up with sheer facts, feel free to change nothing at all :)

**Between {HvC:[text]} you will find explanation and / or opinion.**

### Abbreviations that I use
**Pph = Paragraph**<br />
**IAM = Identity and Access Management**

### Numbered list in the flow of the book
1. Page 30, Pph 1 : SETI@home was the first? https://en.wikipedia.org/wiki/SETI@home 

2. Page 30, Pph 4-1: The wallet manager manages cryptographic keys and the blockchain address -> addresses (plural)
The wallet manager manages cryptographic keys and the related / corresponding blockchain addresses. <br />
{HvC: imo more accurate, In Pph 5 same: 'private key and related blockchain addresses'}

3. Page 30, Pph 4-2:
last sentence ends with "...-> Smart Contract -> Blockchain." Maybe better to amend 'database' : "...-> Smart Contract -> Blockchain -> Database."<br />
{HvC: A blockchain ideally only stores proofs and pointers, it is not a database in the regular meaning of the word. The blockchain proofs -, signs - and 'points to' content in databases.}

4. Page 31, Pph 1: "Without...the blockchain." Maybe add a short sentence between this - and the next sentence: "However, to explore the blockchain no authentication is needed."<br />
{HvC: the verb 'interact' and the noun 'digital identity' are both ambiguous in this perspective. To add data to a blockchain you need to sign (authenticate) with your private key (which represents your digital identity, regardless how secure we think this is). To explore (or: 'see, watch and analyse') data on the blockchain, no authentication is needed. IAM measures imposed on blockchain-users tend to erode the unique benefits of blockchains.}

5. Page 31, Pph 3: ..."protocols led by blockchain," .... -> ..."protocols led by open public blockchain ecosystems,"<br />
{HvC: Just 'blockchain' can't pull off the promise in the whole sentence. It takes to much text here to underpin the necessity of the amendments I suggest, but try me if you don't agree with the importance.}

6. Page 52, Pph 1: encrypted copies of information are stored -> encrypted proofs are stored<br />
{HvC: on a smartly engineered blockchain you won't see much data or encrypted data. See also point 3. }

7. Page 54, Pph 1: ..."in the backend of the internet." -> in the backend of the internet and local data storages.<br />
{HvC: There is no reason to limit the reach, because the proofs on a blockchain can point back to data behind a firewall or an IAM wall and the proofs don't reveal any sensitive data at face value.}

8. Page 65, Pph 2: ETH is the fork, ETC is the original Ethereum chain. 

9. Page 67, Pph 2: "Blockchain protocols operate on top of the internet..." Really? I think they 'currently mainly' operate on top of the internet. Strictly speaking, blockchain protocols don't need the internet.

10. Page 109, Pph 2: ... "and therefore represent a point of centralization." I think this deduction lacks the distinction between Roles and Actors. If it were the individual actors DAOs rely on, then you would be right. But most governance systems are organised around Roles that can be fulfilled by any actor, and by these means, arguably sufficient decentralisation can be achieved.

11. Page 117, Pph 1:  ..."require a majority"... What do you exactly mean? which decision? greater than 50% support? by whom? Anyhow, it can't be stated in general terms. It depends on the topic or the weight of the decision that needs to be made. Some decision need >50%, some >95%. Depends on the details of the bitcoin protocol. Further reading for example: https://medium.com/@galea/bitcoin-development-who-can-change-the-core-protocol-478b8ac5fe43, but many more available online.

12. Page 133, Pph 3: "The question is whether ... is law" Basically this the same point I'd like to make as point 10. It is a role-based power, not identity-based or entity-based. The idea is that anyone can join up with the team and apply for a role. There are consensus rules in the team and / or a DAO that handles the hiring and firing of individuals. Git version management enables decentralised teams to take it one step further: anyone can merge any result from any developer in a new branche and take it from there.

13. Page 134, Pph 1: "Experience from...word." It comes across as an strong opinion. Referring to 10. and 12. I could easily argue against it. But should we argue on this? I would rephrase this because the governance of open public blockchain (or crypto currency based) ecosystem is the best thing we have since sliced bread. Is it perfect?, no of course not, it's in its infancy. But just like the first mass produced cars the far more perfectioned vehicles still have the same building blocks and components present to make the innovation work.

14. Page 140, Pph 2: "Tokens also have the potential ... system." How can tokens do this? Isn't it the ecosystem using tokens that accomplishes the things mentioned in that sentence?

15. Page 147, Pph 2: Diamonds are different, they can be uniquely identified using light beams. The resulting spectrum is like a fingerprint. For that reason you could add diamonds on page 149 to 'a piece of art'. To read more: Everledger was (one of) the first to use this feature  https://www.ledgerinsights.com/everledger-upgrades-blockchain-platform-expands-beyond-diamonds/ .

16. Page 150, Pph 3: "In such cases, authorities could ... Amazon." Yes they can, however, 2 questions: <br />
A. how can you prove that you lost key to the address that they've linked?  <br />
B. how can you prove that you are the only one controlling the key to the public address linked to third party data?
The answer to question A and B is "you can't". That is why cryptocurrencies (and cryptography in a broader sense) have introduced a new situation.

17. Page 157, Pph 1: I think the notion of 'asset backing' needs to be introduced here. If not, this paragraph is a hollow cry. Asset backing is vital. If you can't prove and assure a one to one relation of every asset to its digital representation from start to finish, it makes no sense to use a blockchain for transparency, immutability and traceability. Because: garbage in, garbage out. Asset backing is one of the key problems we have in (agro) supply chains, especially when we're dealing with commodities.

18. Page 158, Pph 1: Php1 is a large paragraph and the question "How would you know?!" There is no way to support the claims. The service the claims (with attestations), you need to actual data and not only the proofs on the chain, represented by a token.

18. Page 168, Pph 2: ..."However many economists would argue ... (GDP)." Why is that a valid claim and uniquely applicable for fiat currencies? You validate the claim by not commenting on the argument with a linking phrase. Is it more reasonable that local or topical tokens and crypto currencies are backed by the specific regional economic activity? I would say yes.

19. Page 168, Pph 4: "the chicken and egg problem" refers to the bootstrapping mechanism that does the job? I don't see the problem, I think it has been solved? Described for example here: https://blog.goodaudience.com/how-you-can-bootstrap-network-effects-in-crypto-3ba4d84c8cb8 but there's a lot on bootstrapping crypto currency networks.

20. Page 170, Pph 2: Consider the legal (backing) issues of these asset backing tokens? To extent your example of real estate tokens: what could come into play is hassle with cadastre, mortgage registry, mandatory life insurance, etc.

21. Page 171, Pph 3: Apart from key management {hvc: I agree with you: a nightmare and a long way to go} we have to consider **back-up** key management or people call it 'smart custodianship' (Christopher Alan) or 'estate planning' (Pamela Morgan).

22. Page 171, Pph 4: "If you can taint..." -> Who is you? I think you suggest 'anyone', but that would not be specific enough. If 'you' is a body with authority or 'you' is just a world citizen, that makes the hell of difference.

23. Page 172, Pph 2: Please explain the "network externalities"

24. Page 172, Pph 3: Please explain the "bottleneck of token trading..." Consider adding 'key management'.

25. Page 173, Pph 3: "Bitcoin does, therefore, not live up to its own ..." -> Bitcoin does, therefore, "not YET live up to its own" ... is safer and more future resistant to state. Because it makes all outcomes possible. 

26. Page 176, Pph 3 bottom: What do you mean with 'stable' value? Compared to what, what is the time frame you observe?

27. Page 182, Pph 3: The possibility of gaming the system / protocol set up by the smart contracts has to be resolved too?

28. Page 185, Pph 1: Complexity >   ->   Centralisation > 

29. Page 185, Pph 4: Derivatives undermine the open public blockchain idea / bitcoin vision. It's a small step to stable coins, but to me it seems a giant leap to derivatives, by suggesting they might be a solution to price volatility. 
{HvC:[Derivatives are an inevitable pain to bitcoin? I don't have a clue how to overcome this in the text. Any creative ideas?]}

30. Page 191, Pph 2 bottom: Exchanges listed ETC mainly from a moral point of view that it was correct to do so. ETH is the fork, ETC the original chain. ETC did not roll back its blockchain. On the contrary, the Ethereum Foundation under the leadership of Vitalik Buterin did the highly disputable thing to push through (in a hastily organised "voting" with consent that would not never pass a democracy test) the decision to roll back the blockchain and undo the theft in favour of a group of DAO-token investors {hvc: Of which I was one, by the way}. The foundation managed to keep the name ETH, but that disguised the fact that ETC is the original chain and ETH is the fork. The DAO fork was the moment the world lost the second immutable decentralised blockchain ecosystem, Ethereum, and because the smaller ETC chain has proved to be vulnerable to 51% attack.

31. Page 215, Pph 1: I would plea for more focus on 'asset backing' here. It is the leading prerequisite for any meaningful discussion about asset tokens and fractional ownership. If you can't prove 1 to 1 asset backing (physical good vs. digital representation) at all times after the 'identification' phase, you're lost. 
It is so hard to do, especially with commodities, that it is no wonder asset backing is one of the least respected and most undervalued? conditions to have to be met for meaningful token schemes.

32. Page 219, Pph 1: + IV Asset Identity & Access Management?

33. Page 230, Pph 2: "the fact that the Bitcoin Network is first and foremost an incentive machine..." -> it is a fact, but certainly not 'first and foremost'. The incentive protocol for miners is just a small building block of the platform of trust that the network constitutes for four different roles supporting few major design principles: e-cash system, immutability, self-sovereignty, decentralisation, neutrality, global, non-censorable. I've never seen "incentive machine" The sentence therefore represents a selective opinion. For consistency reasons I would label the statement as a personal opinion or change the content according to the reality.

34. Page 231, Pph 1:"only a few lines of code" This text snippet is overly used in the book? You could search for it and see whether you agree with my remark, and change the formulation a bit here and there.

35. Page 264, Pph 4: Don't take ERC-20 token standard for granted in the book? There are quite a few known issues with ERC-20 tokens, and an important reason for this might be the observation that ERC20 standard itself is most probably correct and consistent, but the standard leaves too much room/freedom for error and untidiness by users of the standard. 
{HvC: [An analogy: The original programming language C 1970's was not very prescribing too and characterized as an "ugly programming language", because you could write ugly code in it.]}