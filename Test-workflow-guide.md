U .github/workflows imamo test.yaml fajl, koji predstavlja još jedan Check pored Build. S njim se direktno na PR-u mogu videti rezultati testova, i koji tačno testovi padaju i koja je greška.

Testiran je sa slučajevima gde svi testovi prolaze, i gde neki padaju, i čini se da radi isto kao i kada se testovi pokrenu preko Visual Studio. Ali prijavite ako se desi da na nečijem računaru padaju/prolaze testovi koji na Github-u daju drugačiji rezultat.

# Gde se nalaze rezultati testova
Kada se ode na PR, pored Build provere stoji i Test:
<br/>
<p align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/dc2a5a00-666b-4152-962d-91d25aca1e38" />
</p>

Kada se klikne na njega, prvo se otvore detalji izvršavanja provere, a rezultati testa su u Summary:
<br/>
<p align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/9fdb4087-f816-4dee-87b7-6c649c1f1535" />
</p>

# Primer
Prvo se ispiše rezultat provere i koliko je trajala:
<br/>
<p align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b8934f21-c8a4-452f-bb27-dd48e30ac899" />
</p>

Ispod toga su rezultati testa, prvo se navede koliko testova je prošlo/palo u kom modulu:
<br/>
<p align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/0de48124-619e-4942-8079-93ec03dd3239" />
</p>

Dalje se ispiše koji tačno testovi padaju u kom modulu. Za module u kojima svi testovi prolaze se samo ispiše broj testova, dok u modulima u kojima je neki test pao ispiše njegove "test suites" (klase u kojima pišemo testove) i pored svakog testa da li je prošao ili pao (zajedno sa greškom):
<br/>
<p align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/4cdfedfc-44f0-46aa-9a69-2c71f3ec7179" />
<br/>
<br/>
...
<br/>
<br/>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/40c79a24-d4b5-48c6-8755-bd2dd690ab36" />
</p>
