### Exchange Rate for BFcoin to BFtoken 
<br/>
Use the following Recursive Function f() for BFcoin and BFtoken exchange, we may apply candy plans and handling fee later. Here, y is for Year, IR(y) is for US Annual Inflation Rate, INT is for Integer Rounding Function.
<br>

>  a) y < 2018,  f(y) = 0 ;<br>
>  b) y >=2018 && y <2022,  f(y) = 100;<br>
>  c) y >=2022, f(y) = ( 1 + IR(y-1) )  *  f(y-1);  <br>
>    #BFtoken = INT ( # BFcoin  *  f(y)  );  

<br/><br/>