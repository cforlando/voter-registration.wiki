# Search interface

    function receive_search_results(array_of_records) { 
       /* display results, and maybe fill form */
    }
    
    
    function gather_values_and_search(form) {
        var array_of_filled_fields = new Array();
        ...
        search(birth_date_yyyymmdd, array_of_filled_fields, receive_search_results);
    }


    oninput="if (this.value.length > 3) { gather_values_and_search(this.form); }"


# Record format

The record format is an indexed array of strings. You'll have to map the 1st thing to first name, 2nd to middle initial, 3rd...  I don't have the order defined yet.

## activeinactive can be

- ACT active
- INA inactive
- PRE preregistered minors

## party can be

- AIP American’s Party of Florida 
- CPF Constitution Party of Florida 
- DEM Florida Democratic Party 
- ECO Ecology Party of Florida 
- GRE Green Party of Florida
- IDP Independence Party of Florida 
- INT Independent Party of Florida 
- LPF Libertarian Party of Florida
- NPA No Party Affiliation
- PSL Party for Socialism and Liberation - Florida
- REF Reform Party 
- REP Republican Party of Florida 

