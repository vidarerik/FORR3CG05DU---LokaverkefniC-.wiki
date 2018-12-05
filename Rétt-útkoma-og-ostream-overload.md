05.12.2018
Náði loksins að fá rétt printStatus fyrir viðeigandi booking klasa. Það sem það vantaði var að implementa this->getPropertyName() í Constructor hjá öllum booking t.d. Flightbooking constructor.

Bætti einnig við overload operator ostream '<<' til að fá beint tilvik af klasanum.

Svo lenti ég í annað vesen með klasana að það kom bara eitt tilvik af klasanum, það var lagað með því að einfaldlega að laga eina klaufa villu sem var í menuDecision function. Ég declare FlightList klasan inní body hjá menuDecision sem átti í raun að fara í main fallið. Auðvitað þarf að bæta við parameter í function til þess að geti tekið við FlightList object.