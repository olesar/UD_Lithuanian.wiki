### Attributive Genitive constructions
The form in Genitive in preposition to its head (with possessive and attributive meaning) is annotated as NOUN, Case=Gen:   
```
lietuvių	lietuvė		NOUN	Case=Gen|Gender=Fem|Number=Plur	'Lithuanian'
bažnyčios	bažnyčia	NOUN	Case=Nom|Gender=Fem|Number=Plur	'churches'
```
(even if some dictionaries and automatic annotations suggest that they can be adjectives)  

Possessive constructions with the Genitive form of personal pronouns are labeled as PRON, Case=Gen:   
```
jo	jis	PRON	Case=Gen|Definite=Ind|Gender=Masc|Number=Sing	'his'
eilės	eilė	NOUN	Case=Gen|Gender=Fem|Number=Sing			'turn'
```

### Accusativus cum participio construction 
Constructions such as
```
Sakiau		tėvą	  	gerai  	gyvenant .
(He) said	father.Acc	well	lives.Partcp [examples from Arkadjev 2011]
```
(also Genitivus cum participio with negation in the matrix verb:  
```
Policija	neįtaria   Jono  		užmušus		savo žmoną .
Police	  do not suspect   Jonas.Gen (that he) killed.Partcp 	his  wife .)
``` 
are annotated like the following:  
```
1	Sakiau		sakyti		VERB	...	0	root	'say'	
2	tėvą	  	tėvas		NOUN	...	1	obj	'father'	
3	gerai  		gerai		ADV	...	4	advmod	'well'
4	gyvenant 	gyventi		VERB	...	2	acl	'live'
5	.		.		PUNCT	_	1	punct	
```
The Accusative (Genitive) form is considered an object of the matrix verb, and (the rest of) the participle group is attached to the Accusative as an adjectival clause.
