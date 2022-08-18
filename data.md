Vue.createApp({

    data(){

        return {

            enteredValue:'',

            goals:[],

            dynamicLink:'http://www.vue.org',

            htmlContent:`<p><b>India</b>, officially the <b>Republic of India</b> (<a href="/wiki/Hindi" title="Hindi">Hindi</a>: <span title="ISO 15919 Indic (Hindi language) transliteration"><i lang="hi-Latn">Bhārat Gaṇarājya</i></span>),<sup id="cite_ref-31" class="reference"><a href="#cite_note-31">[26]</a></sup> is a country in <a href="/wiki/South_Asia" title="South Asia">South Asia</a>. It is the <a href="/wiki/List_of_countries_and_dependencies_by_area" title="List of countries and dependencies by area">seventh-largest country</a> by area, the <a href="/wiki/List_of_countries_and_dependencies_by_population" title="List of countries and dependencies by population">second-most populous</a> country, and the most populous <a href="/wiki/Democracy" title="Democracy">democracy</a> in the world. Bounded by the <a href="/wiki/Indian_Ocean" title="Indian Ocean">Indian Ocean</a> on the south, the <a href="/wiki/Arabian_Sea" title="Arabian Sea">Arabian Sea</a> on the southwest, and the <a href="/wiki/Bay_of_Bengal" title="Bay of Bengal">Bay of Bengal</a> on the southeast, it shares land borders with <a href="/wiki/Pakistan" title="Pakistan">Pakistan</a> to the west;<sup id="cite_ref-32" class="reference"><a href="#cite_note-32">[f]</a></sup> <a href="/wiki/China" title="China">China</a>, <a href="/wiki/Nepal" title="Nepal">Nepal</a>, and <a href="/wiki/Bhutan" title="Bhutan">Bhutan</a> to the north; and <a href="/wiki/Bangladesh" title="Bangladesh">Bangladesh</a> and <a href="/wiki/Myanmar" title="Myanmar">Myanmar</a> to the east. In the Indian Ocean, India is in the vicinity of <a href="/wiki/Sri_Lanka" title="Sri Lanka">Sri Lanka</a> and the <a href="/wiki/Maldives" title="Maldives">Maldives</a>; its <a href="/wiki/Andaman_and_Nicobar_Islands" title="Andaman and Nicobar Islands">Andaman and Nicobar Islands</a> share a maritime border with <a href="/wiki/Thailand" title="Thailand">Thailand</a>, <a href="/wiki/Myanmar" title="Myanmar">Myanmar</a> and <a href="/wiki/Indonesia" title="Indonesia">Indonesia</a>. India is the fifth largest economy in the world as per World Bank data in 2022.<sup id="cite_ref-33" class="reference"><a href="#cite_note-33">[27]</a></sup></p>`

        }

    },

    methods:{

        addGoal(){

            this.$data.goals.push(this.$data.enteredValue);

            this.$data.enteredValue = '';

        },

        giveGoalDetails(goal){

            if(goal == 'studies'){

                return 'You are an academecian'

            }

            else if(goal == 'sport'){

                return 'You are sprts man'

            }

            else {

                return 'You are am IT guy'

            }



        }

    }

}).mount('#root')

/*
html
*/
[09:59 am] Kashif Delvi
<body>
        <div id="root">
            <div >
                <label for="goal">Goal</label>
                <input type="text" v-model="enteredValue"/>
                <button v-on:click="addGoal">Add Goal</button>
            </div>
            <div v-html="htmlContent">

            </div>
            <ul>
                <a v-bind:href="dynamicLink">Take me to vue.js</a>
                <li v-for="goal in goals">
                    <bold>{{goal}}</bold>
                    {{
                        giveGoalDetails(goal)
                    }}
                </li>
            </ul>
        </div>
        
        <script src="[https://unpkg.com/vue@next"](https://unpkg.com/vue@next%22)></script>
        <script src="app.js"></script>
    </body>

[09:59 am] Kashif Delvi
*{
    box-sizing: border-box;
}
#root{
    margin: 5px;
    max-width: 400px;
    padding: 10px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.3);
}

label{
    font-weight: bold;
}

ul{
    margin: 5px;
    list-style: none;
}

li {
    margin: 5px;
    padding: 5px;
    border: solid 1px #ccc;
}



