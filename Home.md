Welcome to the testing wiki!
https://docs.google.com/document/u/3/d/1wDKvLmaO45DCo-khQZCqB9UBcFHRdaFv7IYclSEtP-8/mobilebasic

https://docs.google.com/document/d/13BcKqrdhb9gVwkHTbho_DdKTEtc1TUJ6/edit?usp=drivesdk&ouid=106282073046643242163&rtpof=true&sd=true

Html
https://drive.google.com/file/d/13tMeeIV6SJSsqHySw-3buyq_t1OonR73/view?usp=drivesdk

Js
https://drive.google.com/file/d/142NbhCuBu6PMFX3dm3teuLF8qTsL8URw/view?usp=drivesdk

Css
https://drive.google.com/file/d/13uK6eajHvpyH0uVEJliF1RVVcMAFZtCL/view?usp=drivesdk

https://github.com/ssa-academy/senior-frontend-developer-assessment

<!DOCTYPE html> 

<html lang="en"> 

  

<head> 

    <title>Haarhius Isaiah Pilongo</title> 
    <style> 
        body { 
            font-family: 'Arial'; 
        } 
        h1 { 
            font-size: 35px; 
        } 
        h3 {
            font-size: 21px; 
            margin-top: 20px; 
        } 

        input { 
            padding: 7px; 
            width: 70%; 
            margin-top: 7px; 
        } 
    </style> 

</head> 
<body> 
    <div class="calculator"> 
        <h1>Haarhius Isaiah Pilongo/Web Developer</h1>
        <h3>Write a program code that will compute and display a monthly installment loan of ₱100,000.00 payable in 12 months with 3.5% interest.
        </h3> 
        <p>Installment Loan: 
            <input id="amount" type="number" 
            onchange="Calculate()"> 
        </p> 
        <p>Interest Rate  : 
            <input id="rate" type="number" 
            onchange="Calculate()"> 
        </p> 
        <!-- <p>Months to Pay : 
            <input id="months" type="number" 
            onchange="Calculate()"> 
        </p>  -->
        <h2 id="total"></h2>
        <br>
        <h2 id="interest"></h2>
    </div> 
    <script src="myJS.js"></script> 
</body> 
</html> 
 function Calculate() { 
    const amount = document.querySelector("#amount").value; 
    const rate = document.querySelector("#rate").value; 
    // const months = document.querySelector("#months").value; 

    // const interest = (amount * (rate)) / months; 
    // const total = ((amount / months) + interest).toFixed(2); 
    // document.querySelector("#interest") 
    const total = amount * (rate/100);
    total = amount + total;
    // const total = amount + interest); 
    document.querySelector("#interest") 
        // .innerHTML = "Total: ₱ " + total + " Interest: " + interest; 
        .innerHTML = "Monthly installment loan: ₱" + total;
}   