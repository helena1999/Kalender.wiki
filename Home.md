Peamiseks layoutiks tegin endale Main layouti,kus on siis näha listi oma päeva ja tulevastest sündmustes. Kuna rakendus on mõeldud kiire elutempoga inimestele (kes ei jõua alati päevikut täita või unustavad selle alatihti kas tööle või koju ning ei ole see kättesaadav just kõige vajalikumal hetkel), siis rakenduse avades on lihtsam kohe näha oma päevakava. Tegu on siis äpiga kus on võimalik siseneda ilma kontota ja ka google kontoga. Google kontoga sisselogimiseks on kasutatud firebase google sisselogimis võimalust. Sündmused salvestatakse sql andmebaasi. Rakendus küll on esialgsest plaanist teistsugune aga funktsioon ja põhimõte on sama.

Main activity:

Deklrareerisin muutujad

ListView eventlist;
DbEvents dbEvents;
DbEvents.DbHelper dbHelper;
EventRowAdapter adapter;



@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

   
 
Kontrollitakse, kas kasutaja on end mingil moel sisse loginud. Vaikimisi on määratud, et sisselogimine on false.

    Intent loginIdent = getIntent();
    Boolean islogin = loginIdent.getBooleanExtra("login", false);

Kui pole sisse logitud, siis viiakse automaatselt Login activitisse.

    if (!islogin) {
        Intent intent = new Intent(this, LoginActivity.class);
        startActivity(intent);
    }


Kui sisselogimine on kontrollitud siis näidatakse andmebaasi sisu.

dbEvents = new DbEvents(this);
showEventsList();

showEventList meetod. Kasutan kursori abi, et saada andmed ning kuvame need listviews ning kui see ebaõnnestub siis kuvatakse teade.

public void showEventsList() {

    Cursor cursor = null;
    try {
        dbEvents.open();
        cursor = dbEvents.show();
    }
    catch(Exception e)
    {
        Toast toast = Toast.makeText(getApplicationContext(), "Error on opening database", Toast.LENGTH_SHORT);
        toast.show();
        e.printStackTrace();
    }

Teen stringi massiivi nimega dataList, sealt võtan andmebaasi andmed ning siis teen integer massiivi, kuhu võtame custom loodud listview id.

    String[] dataList = new String[]{dbHelper.NAME, dbHelper.LOCATION, dbHelper.START_DATETIME, dbHelper.ID};
    int [] destination = new int[]{R.id.event_item_name, R.id.event_item_location, R.id.event_item_time, 0};

Kasutan adapterit, et laadida ühest massiivist andmed teise ning kuvan need customlayout activitys.

    adapter = new EventRowAdapter(MainActivity.this,
            R.layout.customlayout, cursor, dataList, destination);

Kui on toimunud muudatused siis teavitan sellest adapterit.

    adapter.notifyDataSetChanged();
    eventlist = findViewById(R.id.event_list);
    eventlist.setAdapter(adapter);

}

Kustuta event tegevus. Avatakse andmebaas, valitud eventil on id ning kui vajutan kustuta siis värskendatatkse see ka kohe ära.

public void deleteEvent(int eventId){
    dbEvents.open();
    dbEvents.delete(Long.valueOf(eventId));
    showEventsList();

}

viewEvent meetod. Avatakse andmebaasi ning kui klikata sündmuse info nupule siis kuvatakse popup aken kus näidatakse täiendavat sündmuse infot ning antakse ka valida kas lihtsalt aken sulgeda või muuta sündmuse infot. Kui muuta sündmuse infot siis viiakse meid addevent activitysse ning väljades on info kõik sama mida saab muuta. 


public void viewEvent(int eventId){
    dbEvents.open();
    final Cursor event = dbEvents.getById(Long.valueOf(eventId));

    AlertDialog.Builder builder = new AlertDialog.Builder(this);
    builder.setTitle(event.getString(1));
    builder.setMessage("Start time: " + event.getString(4) + "\nEnd time: " + event.getString(5) +  "\n" + "Location: " + event.getString(2) + "\n\n" + event.getString(3))
            .setPositiveButton("Change", new DialogInterface.OnClickListener() {
                public void onClick(DialogInterface dialog, int id) {
                    Intent intent = new Intent(MainActivity.this, AddEventActivity.class);
                    intent.putExtra("id", event.getString(0));
                    intent.putExtra("name", event.getString(1));
                    intent.putExtra("location", event.getString(2));
                    intent.putExtra("description", event.getString(3));
                    intent.putExtra("start_datetime", event.getString(4));
                    intent.putExtra("end_datetime", event.getString(5));
                    startActivity(intent);

                }
            })
            .setNegativeButton("Close", new DialogInterface.OnClickListener() {
                public void onClick(DialogInterface dialog, int id) {
                                   }
            });

    builder.show();
}

Menüü. Seostan menüü ressurssi väljanägemise mainactivityga. Selleks tegin eelnevlt uue menüü ressurssi ja kujundasin väljanägemist.

@Override
public boolean onCreateOptionsMenu(Menu menu) {
    MenuInflater inflater = getMenuInflater();
    inflater.inflate(R.menu.activity_main_actions, menu);

    return super.onCreateOptionsMenu(menu);
}

Selles meetodis ma kirjutan tegevuse nupule. Pluss ehk add nupule (action_addevent) kirjutan, et kui sellele klikata siis viib see meid addevent activitysse kust saab lisada andmebaasi uue sündmuse.

@Override
public boolean onOptionsItemSelected(MenuItem item){
    switch (item.getItemId()) {
        case R.id.action_addevent:
            startActivity(new Intent(MainActivity.this, AddEventActivity.class));
            return true;

        default:
            return super.onOptionsItemSelected(item);
    }


}








Login:

Deklareerin muutujad.

Button button_noauth, button_google;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_login);

Annan nupule noauth väärtuse. Ja lisan ka talle tegevuse. Kui nupule vajutada, siis viiakse sind sündmuste list vaatesse ning vaikimise sisselogimime muudetakse trueks, et ei peaks iga kord seda etappi läbima. Finishiga kogu selle java tegevus lõpetatakse.

    Button button_noauth = findViewById(R.id.button_noauth);
    button_noauth.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            Intent intent = new Intent(getApplicationContext(), MainActivity.class);
            intent.putExtra("login", true);
            startActivity(intent);
            finish();
        }
    });
    
    Button button_google = findViewById(R.id.button_google);
    button_google.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            Intent intent = new Intent(getApplicationContext(), MainActivity.class);
            intent.putExtra("login", true);
            startActivity(intent);
            finish();
        }
    });


EventRowAdapter:

Deklareerin muutujad.

private LayoutInflater mInflater;
String[] mData;
Cursor mCursor;
Context mContext;



public EventRowAdapter(Context context, int layout, Cursor c, String[] from, int[] to) {
    super(context, layout, c, from, to);
    mInflater = (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
    mData = from;
    mCursor = c;
    mContext = context;

}



Deklareerin muutujad, mida soovin kasutada.

public static class ViewHolder {
    public ImageButton delete_button;
    public ImageButton info_button;
    public TextView event_item_name;
    public TextView event_item_time;
    public TextView event_item_location;
}


@Override
public View getView(int position, View convertView, ViewGroup parent) {

    ViewHolder holder = null;
    if (convertView == null) {
        convertView = mInflater.inflate(R.layout.customlayout, null);
        holder = new ViewHolder();
        holder.info_button = convertView.findViewById(R.id.event_item_info);
        holder.delete_button = convertView.findViewById(R.id.event_item_delete);
        holder.event_item_name = convertView.findViewById(R.id.event_item_name);
        holder.event_item_time = convertView.findViewById(R.id.event_item_time);
        holder.event_item_location = convertView.findViewById(R.id.event_item_location);
        convertView.setTag(holder);
    } else {
        holder = (ViewHolder) convertView.getTag();
    }

    holder.event_item_name.setText(mCursor.getString(1));
    holder.event_item_time.setText(mCursor.getString(4));
    holder.event_item_location.setText(mCursor.getString(2));
Kirjutan kustuta nupule tegevuse. Anna sellele ennem väärtuse. Kui nupule klikata siis sündmus ja selle sisu kustutatakse ära mainactivityst.

    final ImageButton delete_button = holder.delete_button.findViewById(R.id.event_item_delete);
    delete_button.setTag(Integer.parseInt(mCursor.getString(0)));
    delete_button.setOnClickListener(new View.OnClickListener() {
        int btnId = (Integer)delete_button.getTag();
        @Override
        public void onClick(View v) {
                 if (mContext instanceof MainActivity){
                ((MainActivity)mContext).deleteEvent(btnId);
            }
        }
    });

Määran info nupule väärtuse. Kui klikata info nupule siis kuvatakse viewEventi kirjutatud tegevus ning on võimalik näha sündmuse täpsemat sisu.


    ImageButton info_button = holder.info_button.findViewById(R.id.event_item_info);
    info_button.setTag(Integer.parseInt(mCursor.getString(0)));
    info_button.setOnClickListener(new View.OnClickListener() {
        int btnId = (Integer)delete_button.getTag();
        @Override
        public void onClick(View view) {
            if (mContext instanceof MainActivity){
                ((MainActivity)mContext).viewEvent(btnId);
            }

        }
    });
    return convertView;

}


DbEvents:

Kontekst liidese muutuja

Context context;

Loon sqlite andmebaasi nimega db.

SQLiteDatabase db;

Loon andmebaasi klassile abilise.

DbEvents.DbHelper dbHelper;

Läbi konteksti liidese saan kätte andmebaasi sisu.

public DbEvents(Context s){
    context = s;
}

Open meetod. See avab andmebaasi. Kasutan andmebaasi abilist, mis saab kätte andmebaasi sisu.

public DbEvents open(){
    try {
        dbHelper = new DbHelper(context);
        db = dbHelper.getWritableDatabase();
    }
    catch (Exception e){
        e.printStackTrace();
    }finally {
        return this;
    }
}

Close meetod. Sulgeb andmebaasi.

public void close (){db.close();}


Insert meetod. Mis laseb andmebaasi sisestada andmeid.

public void insert (String name, String location, String description, String start_datetime, String end_datetime){
    ContentValues values = new ContentValues();
    values.put(dbHelper.NAME, name);
    values.put(dbHelper.LOCATION, location);
    values.put(dbHelper.DESCRIPTION, description);
    values.put(dbHelper.START_DATETIME, start_datetime);
    values.put(dbHelper.END_DATETIME, end_datetime);
    db.insert(dbHelper.TABLE_NAME, null, values);
}


show meetod. Mis laser cursor abiga listviewst valitud andmeid kuvada teises activitys.

public Cursor show (){
    String[] columns = new String [] {dbHelper.ID, dbHelper.NAME, dbHelper.LOCATION, dbHelper.DESCRIPTION, dbHelper.START_DATETIME, dbHelper.END_DATETIME};
    Cursor s = db.query(dbHelper.TABLE_NAME, columns, null, null, null, null, dbHelper.ID + " desc");
    if (s != null){
        s.moveToFirst();
    }
    return s;
}


Määrab ära muutujatele ID, tänu millele klikates rakendus tunneb ära millse väljaga või kirjega on tegu.

public Cursor getById(long id){
    String[] columns = new String [] {dbHelper.ID, dbHelper.NAME, dbHelper.LOCATION, dbHelper.DESCRIPTION, dbHelper.START_DATETIME, dbHelper.END_DATETIME};
    Cursor s = db.query(dbHelper.TABLE_NAME, columns, dbHelper.ID + "=" + id, null, null, null, null);
    if (s != null){
        s.moveToFirst();
    }
    return s;

delete meetod. Avatakse andmebaas, eventi id järgi tuntakse ära millise sündmuse tahan kustutada ning see kusututakse ja andmebaas suletakse.

public void delete (long id){
    open();
    db.delete(dbHelper.TABLE_NAME, dbHelper.ID + "=" + id, null);
    close();
}

update meetod. Andmebaas avatakse. Säilitan väärtused, millega uuendatakse tabelis olevaid ning seejärel andmebaas suletakse.

public void update (long id, String name, String location, String description, String start_datetime, String end_datetime){
    open();
    ContentValues values = new ContentValues();
    values.put(dbHelper.NAME, name);
    values.put(dbHelper.LOCATION, location);
    values.put(dbHelper.DESCRIPTION, description);
    values.put(dbHelper.START_DATETIME, start_datetime);
    values.put(dbHelper.END_DATETIME, end_datetime);
    db.update(dbHelper.TABLE_NAME,values ,dbHelper.ID + "=" + id, null);
    close();


}

Loon andmebaasi abistaja klassi, mis pärib sqlite helperi klassi omadused.


public class DbHelper extends SQLiteOpenHelper {
    public static final String DB_NAME = "kalender.db";
    public static final String TABLE_NAME = "events";
    public static final String ID = "_id";
    public static final String NAME = "name";
    public static final String LOCATION = "location";
    public static final String DESCRIPTION = "description";
    public static final String START_DATETIME = "start_datetime";
    public static final String END_DATETIME = “end_datetime";


Loon tabeli, kus määratakse ära stringide tüübid. Annan ka andmebaasile versiooni numbri. Andmebaasi abiline, kes hangib andmebaasi nime ja ka versiooni.

    public static final String CREATE_TABLE = "CREATE TABLE IF NOT EXISTS " + TABLE_NAME + "(" + ID + " INTEGER PRIMARY KEY AUTOINCREMENT, " + NAME + " TEXT, " + LOCATION + " TEXT, " + DESCRIPTION + " STRING, " + START_DATETIME + " DATETIME, " + END_DATETIME + " DATETIME);";
    public static final int VERSION = 1;

    public DbHelper (Context context){
        super(context, DB_NAME, null, VERSION);
    }




Loon sqlite andmebaasi, kus luuakse tabel/listview.

 @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(CREATE_TABLE);

        }

Uuendan andmebaasi tabelit, vana versioon asendatakse uuega.

        @Override
        public void onUpgrade(SQLiteDatabase sqLiteDatabase, int oldVersion, int newVersion) {
            db.execSQL("DROP TABLE IF EXISTS " + TABLE_NAME);

            onCreate(db);

        }
    }

}



















Drawable/borders.xml

Lõin drawable kausta uue faili borders.xml. Sellega kujundasin edittexti ääri, et visuaalselt ilusam oleks.Määrasin äärise kuju (shape), kui paks(stroke) see peaks olema, selle värvuse(stoke) ja äärte kumeruse(corners). Sama tegin ka nuppudega aga uus fail buttons.xml ja värvuse muutsin tumedamaks.

<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <shape

            android:shape="rectangle">
            <stroke android:width="3dp" android:color="#5F9F9F "/>
            <corners
                android:radius="5dp">

            </corners>

        </shape>
    </item>

</layer-list>

Drawable/buttons.xml

<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <shape
            android:shape="rectangle">
            <stroke android:width="3dp" android:color="@color/colorPrimary"/>
            <corners
                android:radius="5dp">

            </corners>

        </shape>
    </item>

</layer-list>



AddEventActivity:

Deklareerin muutujad

 EditText end_time, begin_time, start_time_clock, end_time_clock;
DatePickerDialog start_event_date_dialog;
DatePickerDialog end_event_date_dialog;
Switch allday;


Seon java klassi selle activityga.

DbEvents dbEvents = new DbEvents(this);


    @SuppressLint("WrongViewCast")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_add_event);

Annan muutujatele väärtuse.

begin_time = findViewById(R.id.begin_time);
end_time = findViewById(R.id.end_time);
start_time_clock = findViewById(R.id.start_time_clock);
end_time_clock = findViewById(R.id.end_time_clock);
allday = findViewById(R.id.switch_allday);


Nendesse sisenditesse ei saa kirjutada ega avane ka klaviatuur.

start_time_clock.setInputType(InputType.TYPE_NULL);
end_time_clock.setInputType(InputType.TYPE_NULL);
begin_time.setInputType(InputType.TYPE_NULL);
end_time.setInputType(InputType.TYPE_NULL);

Sisestatud väärtuste töötlemine. 

Intent changeIdent = getIntent();

EditText name = findViewById(R.id.event);
name.setText(changeIdent.getStringExtra("name"));

EditText location = findViewById(R.id.location);
location.setText(changeIdent.getStringExtra("location"));

EditText description = findViewById(R.id.description);
description.setText(changeIdent.getStringExtra(“description"));

Kuupäevale jätan 10 kohta ning kellaajale 4 järgnevat kohta.

begin_time.setText(changeIdent.getStringExtra("start_datetime").substring(0, 10));
end_time.setText(changeIdent.getStringExtra("end_datetime").substring(0, 10));
start_time_clock.setText(changeIdent.getStringExtra("start_datetime").substring(12, 16));
end_time_clock.setText(changeIdent.getStringExtra("end_datetime").substring(12, 16));

Kuupäeva välja klikates avaneb kalender, kus saab määrata aasta, kuu ja kuupäeva. Määran ära ka mis kujul seda näidatakse mulle. ning kui valmis siis näitab ta seda mulle.


begin_time.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {

        final Calendar calendar = Calendar.getInstance();
        int day = calendar.get(Calendar.DAY_OF_MONTH);
        int month = calendar.get(Calendar.MONTH);
        int year = calendar.get(Calendar.YEAR);

        start_event_date_dialog = new DatePickerDialog(AddEventActivity.this, new DatePickerDialog.OnDateSetListener() {
            @Override
            public void onDateSet(DatePicker datePicker, int year, int monthOfYear, int dayOfMonth) {
                begin_time.setText(String.format("%04d-%02d-%02d", year, monthOfYear, dayOfMonth));
            }
        }, year, month, day);

        start_event_date_dialog.show();

    }

});

Kui klikkan kellaja väljale siis avatakse kellaaja popup aken. Seal saan määrata tunde ja minuteid ning samuti määran ära ka mis kujul seda mulle näidatatkse. Kui kellaaeg valitud siis mulle näidatatakse seda EditTextis.

start_time_clock.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        TimePickerDialog timePickerDialog = new TimePickerDialog(AddEventActivity.this, new TimePickerDialog.OnTimeSetListener() {
            @Override
            public void onTimeSet(TimePicker timePicker, int hourOfDay, int minutes) {
                start_time_clock.setText(String .format("%02d:%02d", hourOfDay, minutes));

            }
        }, 0, 0, false);

        timePickerDialog.show();
    }
});

Kuupäeva välja klikates avaneb kalender, kus saab määrata aasta, kuu ja kuupäeva. Määran ära ka mis kujul seda näidatakse mulle. ning kui valmis siis näitab ta seda mulle.


end_time.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {

        final Calendar calendar = Calendar.getInstance();
        int day = calendar.get(Calendar.DAY_OF_MONTH);
        int month = calendar.get(Calendar.MONTH);
        int year = calendar.get(Calendar.YEAR);

        end_event_date_dialog = new DatePickerDialog(AddEventActivity.this, new DatePickerDialog.OnDateSetListener() {
            @Override
            public void onDateSet(DatePicker datePicker, int year, int monthOfYear, int dayOfMonth) {
                end_time.setText(String.format("%04d-%02d-%02d", year, monthOfYear, dayOfMonth));
            }
        }, year, month, day);

        end_event_date_dialog.show();

    }

});

Kui klikkan kellaja väljale siis avatakse kellaaja popup aken. Seal saan määrata tunde ja minuteid ning samuti määran ära ka mis kujul seda mulle näidatatkse. Kui kellaaeg valitud siis mulle näidatatakse seda EditTextis.


end_time_clock.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        TimePickerDialog timePickerDialog = new TimePickerDialog(AddEventActivity.this, new TimePickerDialog.OnTimeSetListener() {
            @Override
            public void onTimeSet(TimePicker timePicker, int hourOfDay, int minutes) {
                end_time_clock.setText(String .format("%02d:%02d", hourOfDay, minutes));

            }
        }, 0, 0, false);

        timePickerDialog.show();
    }
});

Kui terve päev nupp on sees, siis aeg seadistatakse automaatselt(algusaeg: 00:00 ja lõppaeg 23:59), kui see nupp on sees siis ei ole võimalik lõpu aega sisestada enam. Ja kui nupp on väljas jälle siis antakse ka luba lõpp aeg sisestada.

allday.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
    @Override
    public void onCheckedChanged(CompoundButton compoundButton, boolean b) {
        if(allday.isChecked()) {
            start_time_clock.setText("00:00");
            end_time_clock.setText("23:59");
            end_time.setEnabled(false);
        } else {
            end_time.setEnabled(true);
        }

    }
});




      

Kirjutan save nupule tegevuse. Ja annan sellele väärtuse.

        Button save_btn = findViewById(R.id.btn_save);
        save_btn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

Annan oma muutujatele väärtuse.

                EditText eventname = findViewById(R.id.event);
                EditText location = findViewById(R.id.location);
                EditText description = findViewById(R.id.description);
                EditText start_datetime = findViewById(R.id.event_begin);
                EditText end_datetime = findViewById(R.id.event_end);

Kontrollin kas vajalikud väljad on täidetud. Kui ei ole siis lüüakse ette vastav teade. Vajalikkudeks väljadeks on sündmuse nimi ja selle asukoht.

                Boolean isRequiredFielsAvailable = true;

                if (eventname.getText().toString().trim().length() == 0) {
                    isRequiredFielsAvailable = false;
                }
                if (location.getText().toString().trim().length() == 0) {
                    isRequiredFielsAvailable = false;
                }

                if (!isRequiredFielsAvailable) {
                    Toast toast = Toast.makeText(getApplicationContext(), "Fill required fields", Toast.LENGTH_SHORT);
                    toast.show();
                }
                else
                {
                    try {

Kasutaja poolt sisestatud andmed lisatakse andmebaasi, kasutades loodud muutujaid. Antakse ka teada, kas andmete salvetsamine oli edukas. Peale andmete salvestamist väljad tühjendatakse.
                        dbEvents.insert(eventname.getText().toString(), location.getText().toString(), description.getText().toString(), start_datetime.getText().toString(), end_datetime.getText().toString());
                        Toast toast = Toast.makeText(getApplicationContext(), "Success", Toast.LENGTH_LONG);
toast.show();

    eventname.setText("");
    location.setText("");
    description.setText("");
    start_datetime.setText("");
    end_datetime.setText("");

                        Intent intent = new Intent(getApplicationContext(), MainActivity.class);
                        intent.putExtra("login", true);
                        startActivity(intent);
                        finish();
                    }
                    catch (Exception e)
                    {
                        Toast toast = Toast.makeText(getApplicationContext(), "Error on saving to database", Toast.LENGTH_SHORT);
                        toast.show();
                        e.printStackTrace();

                    }
                }
            }
        });





    }


GoogleServices java:

Deklareerin muutujad.

  GoogleAccountCredential mCredential;
    private TextView mOutputText;
    private Button mCallApiButton;
    ProgressDialog mProgress;

    static final int REQUEST_ACCOUNT_PICKER = 1000;
    static final int REQUEST_AUTHORIZATION = 1001;
    static final int REQUEST_GOOGLE_PLAY_SERVICES = 1002;
    static final int REQUEST_PERMISSION_GET_ACCOUNTS = 1003;

    private static final String BUTTON_TEXT = "Call Google Calendar API";
    private static final String PREF_ACCOUNT_NAME = "accountName";
    private static final String[] SCOPES = { CalendarScopes.CALENDAR_READONLY };

    /**
     * Create the main activity.
     * @param savedInstanceState previously saved instance data.
     */
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

Google nupule vajutatdes avaneb aken, kus saad sisselogida Google kontoga ja milline see välja näeb on siis kirjutatud.

        LinearLayout activityLayout = new LinearLayout(this);
        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.MATCH_PARENT);
        activityLayout.setLayoutParams(lp);
        activityLayout.setOrientation(LinearLayout.VERTICAL);
        activityLayout.setPadding(16, 16, 16, 16);

        ViewGroup.LayoutParams tlp = new ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.WRAP_CONTENT,
                ViewGroup.LayoutParams.WRAP_CONTENT);

Call Api nupu tegevus. Kui nupule klikata, siis avaneb popup aken kus saad valida konto millega sisened ning või logid sisse muu kontoga. 

        mCallApiButton = new Button(this);
        mCallApiButton.setText(BUTTON_TEXT);
        mCallApiButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                mCallApiButton.setEnabled(false);
                mOutputText.setText("");
                getResultsFromApi();
                mCallApiButton.setEnabled(true);
            }
        });
        activityLayout.addView(mCallApiButton);

        mOutputText = new TextView(this);
        mOutputText.setLayoutParams(tlp);
        mOutputText.setPadding(16, 16, 16, 16);
        mOutputText.setVerticalScrollBarEnabled(true);
        mOutputText.setMovementMethod(new ScrollingMovementMethod());
        mOutputText.setText(
                "Click the \'" + BUTTON_TEXT +"\' button to test the API.");
        activityLayout.addView(mOutputText);

        mProgress = new ProgressDialog(this);
        mProgress.setMessage("Calling Google Calendar API ...");

        setContentView(activityLayout);

       Mandaatide ja teenindusobjekti initsialiseerimine. 

       mCredential = GoogleAccountCredential.usingOAuth2(
                getApplicationContext(), Arrays.asList(SCOPES))
                .setBackOff(new ExponentialBackOff());
    }



   Kontrollitakse Api tulemusi. Kui google play teenused pole saadaval siis nõutakse seda, aga kui teenus on olemas siis antakse valida konto ning kontrollitakse ka kas seade on interneti võrguga ühenduses, kui mitte siis kuvatakse ka vastav teade. Kui kõik on korras siis viiakse meid mainactivity vaatesse.

    private void getResultsFromApi() {
        if (! isGooglePlayServicesAvailable()) {
            acquireGooglePlayServices();
        } else if (mCredential.getSelectedAccountName() == null) {
            chooseAccount();
        } else if (! isDeviceOnline()) {
            mOutputText.setText("No network connection available.");
        } else {
    Intent intent = new Intent(getApplicationContext(), MainActivity.class);
            intent.putExtra("login", true);
            intent.putExtra("google-login-name", mCredential.getSelectedAccountName());
            startActivity(intent);

        }
    }

  Lubamised. Määratakse, et manifestis on olemas luba mis lubab kuvada kasutajaid. Ning kuvatakse ka kasutajanimi. Kui kasutaja nimi on valitud siis saadatkse ka vastavad andmed apilt ning kuvatakse mainactivity.

    @AfterPermissionGranted(REQUEST_PERMISSION_GET_ACCOUNTS)
    private void chooseAccount() {
        if (EasyPermissions.hasPermissions(
                this, Manifest.permission.GET_ACCOUNTS)) {
            String accountName = getPreferences(Context.MODE_PRIVATE)
                    .getString(PREF_ACCOUNT_NAME, null);
            if (accountName != null) {
                mCredential.setSelectedAccountName(accountName);
                getResultsFromApi();
            } else {
                // Start a dialog from which the user can choose an account
                startActivityForResult(
                        mCredential.newChooseAccountIntent(),
                        REQUEST_ACCOUNT_PICKER);
            }
        } else {
            // Request the GET_ACCOUNTS permission via a user dialog
            EasyPermissions.requestPermissions(
                    this,
                    "This app needs to access your Google account (via Contacts).",
                    REQUEST_PERMISSION_GET_ACCOUNTS,
                    Manifest.permission.GET_ACCOUNTS);
        }
    }

  
Kontrollitakse Google Play Services teens olemasolu. Antakse luba kasutada seda teenust. Kui Google Play teenus puudub siis kuvatakse vastav teade, kui on korras siis kontrollitakse see apist järele.

    @Override
    protected void onActivityResult(
            int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        switch(requestCode) {
            case REQUEST_GOOGLE_PLAY_SERVICES:
                if (resultCode != RESULT_OK) {
                    mOutputText.setText(
                            "This app requires Google Play Services. Please install " +
                                    "Google Play Services on your device and relaunch this app.");
                } else {
                    getResultsFromApi();
                }
                break;
            case REQUEST_ACCOUNT_PICKER:
                if (resultCode == RESULT_OK && data != null &&
                        data.getExtras() != null) {
                    String accountName =
                            data.getStringExtra(AccountManager.KEY_ACCOUNT_NAME);
                    if (accountName != null) {
                        SharedPreferences settings =
                                getPreferences(Context.MODE_PRIVATE);
                        SharedPreferences.Editor editor = settings.edit();
                        editor.putString(PREF_ACCOUNT_NAME, accountName);
                        editor.apply();
                        mCredential.setSelectedAccountName(accountName);
                        getResultsFromApi();
                    }
                }
                break;
            case REQUEST_AUTHORIZATION:
                if (resultCode == RESULT_OK) {
                    getResultsFromApi();
                }
                break;
        }
    }


Taotluse lubamise tulemused lubatakse läbi.
    
   @Override
    public void onRequestPermissionsResult(int requestCode,
                                           @NonNull String[] permissions,
                                           @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        EasyPermissions.onRequestPermissionsResult(
                requestCode, permissions, grantResults, this);
    }

   
Tagasi kutsung kui lubatud tegevused on juba kasutuses.

    @Override
    public void onPermissionsGranted(int requestCode, List<String> list) {
        // Do nothing.
    }

Tagasi kuntsung kui lubatud tegevused on keelatud.

       @Override
    public void onPermissionsDenied(int requestCode, List<String> list) {
        // Do nothing.
    }

Kontrollitakse, kas seade on võrguga ühenduses. 

       private boolean isDeviceOnline() {
        ConnectivityManager connMgr =
                (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo networkInfo = connMgr.getActiveNetworkInfo();
        return (networkInfo != null && networkInfo.isConnected());
    }

Kontrollitakse kas uusim Google Play teenus on kasutuses.

       private boolean isGooglePlayServicesAvailable() {
        GoogleApiAvailability apiAvailability =
                GoogleApiAvailability.getInstance();
        final int connectionStatusCode =
                apiAvailability.isGooglePlayServicesAvailable(this);
        return connectionStatusCode == ConnectionResult.SUCCESS;
    }

Kui on olemas uusim versioon Google Play teenusest siis tehakse ära ka uuendus sellele.

  
    private void acquireGooglePlayServices() {
        GoogleApiAvailability apiAvailability =
                GoogleApiAvailability.getInstance();
        final int connectionStatusCode =
                apiAvailability.isGooglePlayServicesAvailable(this);
        if (apiAvailability.isUserResolvableError(connectionStatusCode)) {
            showGooglePlayServicesAvailabilityErrorDialog(connectionStatusCode);
        }
    }

Kui Google Play teenus on vanema versiooniga või puudub üldse siis kuvatakse error.


       void showGooglePlayServicesAvailabilityErrorDialog(
            final int connectionStatusCode) {
        GoogleApiAvailability apiAvailability = GoogleApiAvailability.getInstance();
        Dialog dialog = apiAvailability.getErrorDialog(
                this,
                connectionStatusCode,
                REQUEST_GOOGLE_PLAY_SERVICES);
        dialog.show();
    }

      private class MakeRequestTask extends AsyncTask<Void, Void, List<String>> {
        private com.google.api.services.calendar.Calendar mService = null;
        private Exception mLastError = null;

        MakeRequestTask(GoogleAccountCredential credential) {
            HttpTransport transport = AndroidHttp.newCompatibleTransport();
            JsonFactory jsonFactory = JacksonFactory.getDefaultInstance();
            mService = new com.google.api.services.calendar.Calendar.Builder(
                    transport, jsonFactory, credential)
                    .setApplicationName("Google Calendar API Android Quickstart")
                    .build();
        }

Tausta ülesanne mis kontrollib Api üleannet.

         @Override
        protected List<String> doInBackground(Void... params) {
            try {
                return getDataFromApi();
            } catch (Exception e) {
                mLastError = e;
                cancel(true);
                return null;
            }
        }

Võetakse esmase 10 sündmuse loend ning kuvatakse nende sündmuste stringid.

               private List<String> getDataFromApi() throws IOException {
            // List the next 10 events from the primary calendar.
            DateTime now = new DateTime(System.currentTimeMillis());
            List<String> eventStrings = new ArrayList<String>();
            Events events = mService.events().list("primary")
                    .setMaxResults(10)
                    .setTimeMin(now)
                    .setOrderBy("startTime")
                    .setSingleEvents(true)
                    .execute();
            List<Event> items = events.getItems();

            for (Event event : items) {
                DateTime start = event.getStart().getDateTime();
                if (start == null) {
               }
                eventStrings.add(
                        String.format("%s (%s)", event.getSummary(), start));
            }
            return eventStrings;
        }


        @Override
        protected void onPreExecute() {
            mOutputText.setText("");
            mProgress.show();
        }

Google api sündmuste hankimine.

        @Override
        protected void onPostExecute(List<String> output) {
            mProgress.hide();
            if (output == null || output.size() == 0) {
                mOutputText.setText("No results returned.");
            } else {
                output.add(0, "Data retrieved using the Google Calendar API:");
                mOutputText.setText(TextUtils.join("\n", output));
            }
        }



        @Override
        protected void onCancelled() {
            mProgress.hide();
            if (mLastError != null) {
                if (mLastError instanceof GooglePlayServicesAvailabilityIOException) {
                    showGooglePlayServicesAvailabilityErrorDialog(
                            ((GooglePlayServicesAvailabilityIOException) mLastError)
                                    .getConnectionStatusCode());
                } else if (mLastError instanceof UserRecoverableAuthIOException) {
                    startActivityForResult(
                            ((UserRecoverableAuthIOException) mLastError).getIntent(),
                            REQUEST_AUTHORIZATION);
                } else {
                    mOutputText.setText("The following error occurred:\n"
                            + mLastError.getMessage());
                }
            } else {
                mOutputText.setText("Request cancelled.");
            }
        }
    }

}




 








