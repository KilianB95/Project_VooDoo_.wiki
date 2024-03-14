# Technisch ontwerp

# Spawn Mechanic:
  Wij hebben gebruik gemaakt van object pooling in ons spawn mechanic. 
  Hierbij hebben wij ook een research na gedaan en waarom dit de juiste beslissing voor ons is geweest.
  Als wij gebruik hadden gemaakt van Instantiaten en Destroy(GameObject) gaat dat in langer termijn performance issues geven.
  Zoals haperingen en FPS drops, Met object pooling heb je daar geen last van.
  De objecten staan al in de engine ergens verstopt en zet ze op true als ze gespawned moeten worden en worden weer inactief.
  Op het moment dat zij door een collider heen gaan waardoor de cycle opnieuw begint. Je hebt hier geen last van dat er steeds.
  Nieuwe objecten worden geinstantieerd waardoor je geen performance issues zal treffen.
  Deze manier is en was de juiste oplossing om zo onze spawn mechanic tot zijn werking te krijgen.

# Power-Ups:
  De powers ups zijn research naar gedaan, verschillende games hadden verschillende manier van hoe de functionaliteit was van een power up.
  De een had een manier dat je een extra hit had en dat ze random in de wereld waren na mate je het spel verder vordert. 
  En sommige waren er gewoon ineens in je beeld. Wij dachten zelf aan waarom niet laten in spawnen. Zodat je ze ziet aan komen.
  Waardoor je de speler in dubio trekt wil je voor de power up gaan of probeer je t niet riskeren omdat je miss anders tegen een obstakel aankomt en af 
  bent. De power up werkt eigenlijk best simpel we maken gebruik van een power up handler waardoor wij t script voor meerdere power ups kunnen gebruiken.
  Waardoor er een nieuw power up die bedacht is en wordt dat je die gemakkelijk aan de power up handler kan zetten waardoor de functionaliteit meteen 
  werkt.

# Parallax:
  Met parallax hebben we verschillende researches gedaan, naar 1 bewegende achtergrond met steeds een oplopende snelheid, en naar verschillende 
  achtergronden die randomized erin zouden komen met verschillende snelheden. Aleen die 2 waren het toch net niet. Waarop we dus kwamen om parallax te 
  maken basically verschillende achtergronden die onafhankelijk van elkaar zijn met een andere snelheid die toepasbaar is door 1 script waardoor je de 
  snelheden gemakkelijk kon aanpassen zonder nog extra toevoegingen toe te passen. Deze manier die wij hebben toegepast is juist de manier die het beste 
  werkte en met wat kleine problemen snel kon worden gefikst. Dankzij parallax hebben we een illusie kunnen maken waardoor het lijkt dat de speler altijd 
  naar voren rent wat eigenlijk het tegendeel is. De parallax is een abstracte manier om een endless runner te kunnen creëren met verschillende 
  achtergrond snelheden.
  