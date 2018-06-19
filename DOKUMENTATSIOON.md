Rakendust võivad kasutada igaüks kel vähegi huvi selle vastu on, kuid eelkõige on sellest huvitatud nooremad lapsed ehk siis rohkem nendele. Trips-traps-trulli mängu eesmärk on on seada ühesugused kujundid horisontaalsele, vertikaalsele või diagonaalsele reale. Mängijad asetavad kordamööda X või O kujundeid mängulauale, püüdes saada kolm ühesugust kujundit ühte ritta.




  
    private int size; // # Muutuja size # 
    TableLayout mainBoard; // # mainBoard muutuja
    TextView tv_turn; // tv_turn muutuja
    char [][] board; // Laua muutuja
    char turn; // turn Muutuja

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_board);

        size = Integer.parseInt(getString(R.string.size_of_board)); // Parseb size_of_board stringi ning paneb selle size muutujasse
        board = new char [size][size]; // Paneb board muutujale 2 uut muutujat size muutujast
        mainBoard = (TableLayout) findViewById(R.id.mainBoard);  // Otsib projektist id järgi üles mainBoard-i ning paneb selle muutujasse mainBoard
        tv_turn = (TextView) findViewById(R.id.turn); // Otsib projektist id järgi üles turn-i ning paneb selle muutujasse tv_turn

        resetBoard(); // Kutsub välja resetBoard() funktsiooni
        tv_turn.setText("Kord: "+turn); // Muudab tv_turn teksti sulgudes olevaks tekstiks
        
        /* Teeb boardi */
        for(int i = 0; i<mainBoard.getChildCount(); i++){ // for tsükkel, mille suurim suurus on mainBoardi childcount
            TableRow row = (TableRow) mainBoard.getChildAt(i); // row muutuja, mille suuruseks on mainBoardi ChildAt suurus. Sulgudes i tuleb for tsükklist
            for(int j = 0; j<row.getChildCount(); j++){ // for tsükkel, mille suurim suurus on row-i childcount
                TextView tv = (TextView) row.getChildAt(j); // tv muutuja, mille suuruseks on row-i ChildAt suurus. Sulgudes j tuleb for tsükklist
                tv.setText(R.string.none);
                tv.setOnClickListener(Move(i, j, tv));
            }
        }

        Button rstbtn = (Button) findViewById(R.id.reset); // Otsib projektist reset buttoni ning paneb selle rstbtn muutujale
        /* Tehakse nupp peale vajutavaks */
        rstbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            /* Siis kui nupule vajutatakse */
            public void onClick(View v) {
                Intent current = getIntent(); // Võtab praeguse intenti ja paneb selle muutujale current
                finish(); // Lõpetab 
                startActivity(current); // Alustab currenti
            }
        }); 
    }

    /* resetBoard funktsioon, mis muudab boardi tühjaks */
    protected void resetBoard(){
        turn = 'X'; // Muudab turni X-iks, ehk mängu alustab X
        for(int i = 0; i<size; i++){ // For tsükkel mille max suurus on size
            for(int j = 0; j<size; j++){ // For tsükkel mille max suurus on size
                board[i][j] = ' '; // Muudab mõlemad i ja j tsükklid tühjaks
            }
        }
    }

    protected int gameStatus(){

        //0 Jätka
        //1 X Võidab
        //2 O Võidab
        //-1 Viik

        int rowX = 0, colX = 0, rowO = 0, colO = 0; // Teeb X ja O-le rea ja tulba muutujad
        for(int i = 0; i<size; i++){ // For tsükkel mille max suurus on size
            /* Kontrollib kõik võimalikud võimalused, kes, kas ja kuidas võidab */
            if(check_Row_Equality(i,'X'))
                return 1;
            if(check_Column_Equality(i, 'X'))
                return 1;
            if(check_Row_Equality(i,'O'))
                return 2;
            if(check_Column_Equality(i,'O'))
                return 2;
            if(check_Diagonal('X'))
                return 1;
            if(check_Diagonal('O'))
                return 2;
        }

        boolean boardFull = true; // Paneb, et laud on täis, ehk true
        for(int i = 0; i<size; i++){ // For tsükkel mille max suurus on size
            for(int j= 0; j<size; j++){ // For tsükkel mille max suurus on size
                if(board[i][j]==' ') // Kui board on tühi
                    boardFull = false; // Kui laud ei ole täis, siis returnib false
            }
        }
        if(boardFull)
            return -1; // Kui laud on täis, siis returnib -1, muidu returnib 0
        else return 0;
    }

    /* Kontrollib diagonaalselt mängija järgi */
    protected boolean check_Diagonal(char player){
        int count_Equal1 = 0,count_Equal2 = 0; // Muutujad count_equal 1 ja 2, millega kontrollida kas võidab või mitte
        for(int i = 0; i<size; i++) // For tsükkel mille max suurus on size
            if(board[i][i]==player) // Kui board suurustega i ja i võrdub player-iga
                count_Equal1++; // count_equal1 saab ühe juurde
        for(int i = 0; i<size; i++) // For tsükkel mille max suurus on size
            if(board[i][size-1-i]==player) // Kui board suurustega i ja size-1-i võrdub player-iga
                count_Equal2++; // count_equal2 saab ühe juurde
        if(count_Equal1==size || count_Equal2==size) // Kui count_equal1 või 2 võrdub size-ga, läheb edasi
            return true; // player võitis
        else return false; // player ei võitnud
    }

    /* Kontrollib rida mängija järgi */
    protected boolean check_Row_Equality(int r, char player){
        int count_Equal=0; // Muutuja count_equal mille suuruseks on 0
        for(int i = 0; i<size; i++){ // For tsükkel mille max suurus on size
            if(board[r][i]==player) // Kui board suurustega r ja i võrdub player-iga
                count_Equal++; // Lisab count_equal-ile ühe juurde
        }

        if(count_Equal==size) // Kui count_equal on võrdne size-ga siis player võitis
            return true;
        else
            return false; // Muidu player ei võitnud
    }

    /* Kontrollib tulpa mängija järgi */
    protected boolean check_Column_Equality(int c, char player){
        int count_Equal=0; // Muutuja count_equal mille suuruseks on 0
        for(int i = 0; i<size; i++){ // For tsükkel mille max suurus on size
            if(board[i][c]==player) // Kui board suurustega i ja c võrdub player-iga
                count_Equal++; // Lisab count_equal-ile ühe juurde
        }

        if(count_Equal==size) // Kui count_equal on võrdne size-ga siis player võitis
            return true;
        else
            return false; // Muidu player ei võitnud
    }

    /* Kontrollib, kas kastis on midagi või mitte */
    protected boolean Cell_Set(int r, int c){
        return !(board[r][c]==' ');
    }

    /* Funktsioon mängu lõpetamiseks */
    protected void stopMatch(){
        for(int i = 0; i<mainBoard.getChildCount(); i++){ // Võtab mainboardi childcounti
            TableRow row = (TableRow) mainBoard.getChildAt(i); // row muutuja, mille suuruseks on mainBoardi ChildAt suurus. Sulgudes i tuleb for tsükklist
            for(int j = 0; j<row.getChildCount(); j++){ // Võtab row-i childcounti
                TextView tv = (TextView) row.getChildAt(j); // tv muutuja, mille suuruseks on row-i ChildAt suurus. Sulgudes j tuleb for tsükklist
                tv.setOnClickListener(null); // Muudab tv OnClickListeneri nulliks
            }
        }
    }
    //Siin kuvatakse tekst kui keegi võidab, kaotab või tekib viik.
    View.OnClickListener Move(final int r, final int c, final TextView tv){

        return new View.OnClickListener() {
            @Override
            // Kui selle onClick funktsioon välja kutsutakse
            public void onClick(View v) {

                if(!Cell_Set(r,c)) { // Kontrollib, et poleks kastis midagi
                    board[r][c] = turn; // Muudab board[r][c] muutuja turn-iks, mis tol hetkel on
                    if (turn == 'X') { // Kui on X-i kord
                        tv.setText(R.string.X); // Muudab tv teksti R.string.X
                        turn = 'O'; // Muudab korra O peale
                    } else if (turn == 'O') { // Kui on O kord
                        tv.setText(R.string.O); // Muudab tv teksti R.string.O
                        turn = 'X'; // Muudab korra X peale
                    }

                    if (gameStatus() == 0) { // Kui mängustaatus on 0, siis mäng läheb edasi
                        tv_turn.setText("Kord: " + turn); // Muudab tv_turni teksti selleks, kelle kord on
                    }
                    else if(gameStatus() == -1){ // Kui mängustaatus on -1, siis mäng jäi viiki
                        tv_turn.setText("Mäng: Viik"); // Muudab tv_turni teksti selleks, kui mäng jäi viiki
                        stopMatch(); // Lõpetab matchi
                    }
                    else{ // Kui ükski ülevalt pole
                        tv_turn.setText(turn+" Kaotas!"); // Muudab tv_turni teksti selleks, kes kaotas
                        stopMatch(); // Lõpetab matchi
                    }
                }
                else{ // Kui kastis on juba midagi, annab teadad, et tuleb valida uus kast
                    tv_turn.setText(tv_turn.getText()+" Palun valige kast kuhu ei ole veel märki pandud");
                }
            }
        };
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // see lisab toimingiribale elemendid, kui need on olemas.
        getMenuInflater().inflate(R.menu.menu_board, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        // Handle action bar item clicks here. The action bar will
        // automatically handle clicks on the Home/Up button, so long
        // as you specify a parent activity in AndroidManifest.xml.
        int id = item.getItemId();

        //noinspection SimplifiableIfStatement
        if (id == R.id.action_settings) {
            return true;
        }

        return super.onOptionsItemSelected(item);
    }
}

    