* **Engine:** node-webkit
* **Languages:** JavaScript
* **Libraries**: node.js / more JS libraries

Notes: 
- Please read the [story article](https://github.com/MKelm/mct/wiki/Story) first, because the concept depends on story information.
- Read the [planets article](https://github.com/MKelm/mct/wiki/Planets) for more information about available locations
- Read the [technology article](https://github.com/MKelm/mct/wiki/Technology) for more information about technology development and technology levels
- Read the [products article](https://github.com/MKelm/mct/wiki/Products) for more information about products and purposes.

## Introduction
The game should offer a tycoon like game which simulates the build process of a mass control system with a company. The company should gain influence on other companies to get new knowledge, to gain influence on politics to make new products possible and to gain influence on mafia to get secret information and knowledge. The game should contain different types of influence on companies, mafia and politics. It should make technology, software products for (mass) control with relations to drugs and advertisements and with existing/future knowledge possible. 

The game should start in 1984 with a fictive company and should take 1000 years until the year 2984. It should make company extension possible, from earth to wide areas of the universe. The game should contain chapters with a story for the earth, other planets and so on, mainly fictive. The game contains a fictive story but should have relations to real information. The game is not a game with a good guy, but the approach of the game is to educate the player about bad consequences of mass control by humans and aliens.

## Time progress

The time progress concept of MCT should be mixed, turn-based and real-time. The main progress is a turn for each quarter of a year. The amount of calculations of the market can exceed it's complexity quickly while the game process, so this might be a good approach for fewer limitations in complexity of the market process than a real-time process. Especially in the later game process with planet expansions, different mixed markets and extended research / product options. The turn-based concept should include a real-time progress for internal company development. So the real-time of a quarter can be limited to e.g. three minutes for the three months. That results in 4000 turns and a maximal play time of 200 hours per game. A turn-based solution as base is quite realistic because the company can get data about other companies and other institutions at the beginning of every quarter. But the calculations of the internal development of products or new buildings should be in real-time, because these calculations does not depend on external resources directly. If a player jumps to the next quarter, the rest of real-time will be skipped. Of course the internal process will calculate the full real-time of the chapter for a certain internal development.

## Investments

The basic functions of the company at the game start are investments into other companies mainly, because the player has a start budget, but his research experience for mass control products is very limited. So he can not produce many products or build large factories / offices. The company starts with TL1 for products which depends on limited student experiences and the mixed experiences of older SL members only. The available possibilities of investments depends on the insider information about the existing technology/software markets the player gets at the start of the game and his secret society contacts.

To increase the influence on other companies the player can invest in technology companies for computer, telephone, net infrastructure and satellite/space. The investments in software companies are possible too, which work for intelligence agencies, security solutions or analyse tools. The player can not invest in other companies of the mass control market. But at the start he is the only company for mass control products, this is going to be changed over time.

## SL / Mafia / Politics interactions

The player has limited possibilities to interact with politics and mafia at the start. Successfull politics / mafia operations need the contacts from the SL secret society. But the game does not work without the SL secret society connection and if the player has a profit in a quarter the SL secret society will get a share of it to support the benefits of the secret connection. It might be interesting if the player has a SL influence level too and can unlock some special features there. But the concept does not include this yet.

The influence on politics can be increased by donations. The player can support different law developments by donations and a higher influence can unlock more functions later. Specific (new) laws can have positive effects on the technology and software development process.

The influence on mafia can be increased by secret investments using contacts in the SL secret society. These investments will support illegal trade of drugs and weapons and can have a positive effect on the drug / weapon development process. 

Certainly the player risks to get caught by the police through this. This can have a negative effect for the company image respectively on the whole influence values of the company and the player has to pay a bribe. 

If the player has no money left the game will end, in every case. The SL secret society is not going to support a member who failed any longer and will start a contract killing, to remove the player and all his experience about the secret society.

## Profitsharing

With a certain value of influence the player gets the possibility to get a profitsharing in a company and in mafia over a certain period of time. The length of the period has an effect on the high of profit out of the profitsharing. The high of profit can have a negative effect on the influence value for the related company / mafia. The calculation for the risk to decrease influence should depend on a probability.

## Technology / Software research process

After the player has done some investments in companies and if the influence value in relation to another company exceeds a certain limit, the player can have access to the research process of the company. The player have to invest a certain budget into the research process of a company every quarter. The player will get research points if he gets access to a success in the research process of a certain company. This research successes will generate research points for the own technology level. But the player will get more research points if the company has a higher rank in a certain market. 

To make the research process in relation to investments interesting, an algorithm should change company ranks every quarter a little bit. The player can get an overview like a stock ticker about changes of ranks.

The own technology level is splitted into the research types of certain technology/software companies and the costs for research depends on the following ranking:
* Satellite/Space: Research knowledge for own technology
* Net infrastructure: Research knowledge for own technology
* Computer: Research knowledge for own technology
* Telephone: Research knowledge for own technology (cheapest technology)
* Intelligence agencies software: Research knowledge for own surveillance software
* Security software: Research knowledge for own crack software
* Analysis software: Research knowledge for own analysis software (cheapest software research type)

Software is cheaper than technology in general. The sum of all research types will generate the whole points for the technology level of the own company, for own products. The technology levels have an own story line to introduce new products with extended technologies/solutions, see story article.

A new TL will stop the possibility to get more research points. The player has to reach a new level of influence first, to get research points again with the special research investment every quarter.

An example value for the amount of companies can be 50 companies for each research field and 350 companies overall.

## First politics extensions and laws for research / technology level

The laws for mass control products are available through the introduction story mainly. But to use further technology levels the player needs more / new laws, e.g. to reduce human and privacy rights.

The production of products which uses satellite/space level 1 technology needs a certain influence level in a special politics sector, e.g. space authorities access and a special law, to introduce private products with this technology. It depends on the politics story and can be accelerated by special donations in politics.

Depending on the TL the space authorities access needs a special donation every quarter, to uphold the access.

The production of products which uses TL1 from intelligence agency software needs a certain influence level in in a special politics sector, e.g. intelligence agency access and a special law related to this. It depends on the politics story and can be accelerated by special donations in politics. 

Depending on the TL the intelligence agency access needs a special donation every quarter, to uphold the access.

## Illegal technology / software research

If the player has a certain level in security software and a certain level of mafia influence, he can use the mafia to make burglaries to set up root kits in other companies for spying. The needed level of security software and mafia influence increases if you want to set up more root kits. And a root kit will be deleted after some quartals if the related company makes a security update.

This type of research does not need investments into other companies, but you will get a random research type and you will get a fixed amount of research points depending on your current product TL. The costs for a root kit are as high as the average investment costs in research fields of companies + 10%.

These operations have a high risk as usual for mafia operations.

## Advertisement investments and research

The game contains another market for investments, it contains the advertisement market, but the access is limited. The contacts to this market are for funding companies only, which will have an effect on three fields:
- Thoughs
- Visual
- Acoustic (cheapest research field)

Each company will have a mixed share of fields and the whole costs for research successes will depend on this mixed shares. The funding companies have ranks and additionally shares of research fields, which differ in each company. It works like in technology/software companies, if the player reaches a certain level of influence in a certain funding company he can have access to research successes with a special investment every quarter and so on. An algorithm should change the rank and the shares of research fields every quarter a little bit, and the player should get information about these changes.

You can not make illegal research in this market, because the funding companies make their funding into different projects on the market at once and merge different research successes. The risk for illegal operations is to high in relation to the effort of setting up root kits in the funding companies and all related advertisement companies depending on the current project mix of a funding company.

The costs for research with companies which uses a mixed share of technology fields is cheaper but makes the handling more complex, because this solution offers more variations of research speeds in different fields. So it might need more investments in more companies to get a more or less stable speed.

An example for the amount of funding companies can be 50.

## Drug investments and research

It works like the investments in advertisement funding companies, you can invest in different drug laboratories with different shares of research fields:
- Acoustic hallucinations
- Hallucinations
- Mood variations (cheapest research field)

The laboratories market works like the market for advertisement funding companies. Of course the illegal research is not available, because the mafia do not want to install root kits in their own business and the drug research is illegal mostly. 

An example for the amount of drug laboratories can be 50. 

## Further politics extensions and laws for drug research

Of course the illegal drug research has a risk, but you can reduce this risk with special donations for a politics field, e.g. drug informing. And with a certain level of influence in this field maybe you can make laws for a certain product TL with drug research possible.

## Product production

If the player has a certain TL he can select a available product to build a factory for technology products or an office for software products, or both for more advanced products using technology and software. 

The size of a factory or office will increase the product output but will increase a fixed amount of costs for maintenance too. Both buildings have cost sliders for:
- Money for employees -> Speed, Quality
- Money for equipment -> Speed, Quality
- Money for transport / distribution -> Sales, earnings

A better equipment reduces the costs for employees slightly, because less employees are needed if the building has more modern machines. The money for transport / distribution is generally important to generate earnings. The needed money for this depends on the production speed overall and a better quality will generate higher earnings.

Technology products can be combined with drugs too, e.g. for implantation with a special impact. And software can be combined with advertisement elements/functions too, e.g. to get a special type of manipulation. Of course combined technology / software products using drugs and advertisements are the most efficient control products.

The mass control market have a level of customer demand for each product, if the player produces more than this level, the costs for production/distribution can get higher than the income because the player can not sell more products than demanded. The product price for customers depend on the current coverage of the customer demand.

## Product purpose and effects

Depending on the product it can have one or more purposes and related effects, examples:
- Tracking (+ politics influence = more control for politics, + software markets influence = makes more tracking software possible)
- Basic package (+ technology markets influence = makes more technology extensions possible)
- Advertisement (+ advertisement market influence = makes more advertisement projects possible)
- Drug use (+ mafia / drug market influence = users get addicted to drugs and want to use more drug types)

The high of positive effects depends on the own company market share and the product share in the own company.

Drugs use can have more effects:
- Increases the popularity of a product over a time, because people get addicted and want that their friends use it too
- Risk, can decrease the product popularity after a time, if the product gets the probability of side effects

## Research decisions in other companies

If the player reaches a certain level of influence he can have access to a research decision of a company at the end of every quarter. A higher influence has a more positive effect on the decision of all decision makers in a company overall. The decisions can have a positive or negative effect on the ranking value of a company. The decision type is random and uses a set of predefined decision texts.

E.g. a decision text for a satellite company can include, "Should we make more satellites for radio broadcast?"

The game does not contain a takeover function for a company, because the focus is to control the research of another company only.

## Decisions for advertisement and drug research

The decisions depend on the influence too, but the decisions are related to a random research type in a company at the end of every quarter. The player can increase or decrease a certain research type with the decision with a probability depending on the influence.

## Though control

The though control features should have an impact on companies of different research fields, mafia and politics and their success. The possibilities of though control depends on the own research level of products and on a certain planet. In addition the effectiveness depends on the amount of market share on the mass control market.

The amount of market share is the probability of a successfully though control operation. But if an operation fails, it will create violance and revolutions. This can decrease the influence values of the mass control market respectively your own influence values and can make operations of politics and mafia less successfull. A phase of violance and revolutions needs more investements into politics and mafia warfare to terminate it. The decreased influence will not increase while such a phase is in progress, but the values will get to the normal level after such a phase has been terminated.

## SL power development and consequences

After the player reaches a certain TL for products, SL can increase the power in relation to politics and mafia. More influence in politics / mafia can improve the conditions on the market, but more features in politics / mafia depend on the power of SL connections mainly.

If the TL for SL power reaches a certain level, the event can be used e.g. to launch a story event, like a new planet expansion is possible. An early transfer/expansion to the new planet can be riskily if the new planet market has a higher TL, because the player with a lower TL needs a lot of money to gain a good market position there.

E.g. the TL difference between own company and new planet market TL can be 20%. This difference can vary by using a special probability for each new planet. More planet stability reduces the amount of this difference and can make earlier trade/expansions more attractive.

## Trade with other planets

The later game process includes the possibility to trade with other planets, especially with companies on other planets. The player has to donate in a special field of politics for trading first to get new laws for trading with other planets. The new planet will be selected randomly from the current available planet list.

Trading is the first feature which includes the costs for currency change. And the amount of costs depend on the trust level between two planets. New connections to another planet have a low trust level. Normally the trust level increases with the age of the connection but the stability of a planet can have an impact on the trust level between two planets.

The stability can decrease by:
- revolutions/violence as a result of failed though control operations
- bad political decisions based on random politics events
- a high amount of investments into mafia

Functions to reduce the probability of instability:
- Investments in politics can reduce instability

Further connections to new planets depend on the trust level of existing trade connections. The probability to find a new planet for trading increases every quarter, if the overall trust level do not decrease. After a new planet has been found, the probability will be an initial value again. Additionally the TL of satellite technology is a factor to increase the probability to find new planets for trading.

A higher cash flow for trading increases the probability to get new products for trading. The income for own products and the income to resell products from other planets, depends on the difference in product TL. If a planet has races with higher TL it is more attractive to resell products from this planet. If a planet has races with lower TL it is more attractive to sell own products.

Selling own products to other planets can be attractive too, if the player produces more than the customer demand. The income for a product unit is less high than on the current planet market, because the reseller has to pay the distribution costs on the other planet. If the player is a reseller of products, he has to pay the distribution costs too on the current planet. But the purchase price is less high than a production price.

## Expansions to other planets

More donations for external politics and more planet stability can increase the probability to get a new planet connection for an expansion. The new planet will be selected randomly from the current available planet list. 

In contrast to planets of trade connections, expansions need planets with a free race slot. The technology company TL of the player race on the new planet will depend on the TL of technology markets from the source planet race. E.g. if a human race have a maximal TL of 2 for technology companies, because they got new technologies from a TL 2 race, the technology companies of humans will start with TL 2 on the new planet.