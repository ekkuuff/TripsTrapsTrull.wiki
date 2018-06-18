Rakendust võivad kasutada igaüks kel vähegi huvi selle vastu on, kuid eelkõige on sellest huvitatud nooremad lapsed ehk siis rohkem nendele. Trips-traps-trulli mängu eesmärk on on seada ühesugused kujundid horisontaalsele, vertikaalsele või diagonaalsele reale. Mängijad asetavad kordamööda X või O kujundeid mängulauale, püüdes saada kolm ühesugust kujundit ühte ritta.

`

@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_board);

        size = Integer.parseInt(getString(R.string.size_of_board));
        board = new char [size][size];
        mainBoard = (TableLayout) findViewById(R.id.mainBoard);
        tv_turn = (TextView) findViewById(R.id.turn);

        resetBoard();
        tv_turn.setText("Kord: "+turn);

        for(int i = 0; i<mainBoard.getChildCount(); i++){
            TableRow row = (TableRow) mainBoard.getChildAt(i);
            for(int j = 0; j<row.getChildCount(); j++){
                TextView tv = (TextView) row.getChildAt(j);
                tv.setText(R.string.none);
                tv.setOnClickListener(Move(i, j, tv));
            }```