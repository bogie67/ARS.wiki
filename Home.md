**Welcome** to the ARS wiki!

    mantra  create ReS && cd ReS
    mantra g module asset
    mantra g container asset:articolo
    mantra g action asset:articolo
    mantra g container asset:rubrica
    mantra g action asset:rubrica
aa
  
    mantra g collection articoli -s collection2
    mantra g publication articoli
    mantra g method articoli

    meteor remove autopublish

client/modules/asset/components/articolo.jsx
    import React from 'react';

    export default class Articolo extends React.Component {
      render() {
        var articolo = this.props.articolo;
        return (
          <div>
            <h3>{articolo.titolo}</h3>
            <p>{articolo.testo}</p>
          </div>
        );
      }
    }


    export default Articolo;

client/modules/asset/components/rubrica.jsx

    import React from 'react';
    import Articolo from './articolo.jsx';

    class Rubrica extends React.Component {
      render() {
        // var articoli = this.props.articoli; // `viewer` is the active user

        var articoli = [
          {titolo: 'Titolo1', testo: 'Testo1'}
        ];
        return (
          <div>
            {articoli.map(articolo => <Articolo articolo={articolo} />)}
          </div>
        );
      }

      loadMore() {
        // TODO: fetch more stories
      }
    }

    export default Rubrica;




