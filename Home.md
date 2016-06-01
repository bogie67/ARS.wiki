**Welcome** to the ARS wiki!

    mantra  create ReS && cd ReS
    mantra g module asset
    mantra g container asset:articolo
    mantra g action asset:articolo
    mantra g container asset:rubrica
    mantra g action asset:rubrica
aa
  
    mantra g collection articoli -s collection2

    mantra g collection articoli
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

client/modules/asset/containers/articolo.js

    import {useDeps, composeAll, composeWithTracker, compose} from 'mantra-core';

    import Articolo from '../components/articolo.jsx';

    export const composer = ({context}, onData) => {
      const {Meteor, Collections} = context();

      const {Meteor, Collections} = context();
      if (Meteor.subscribe('entries.single', entryId).ready()) {
        const entry = Collections.Entries.findOne(entryId);
        onData(null, {entry});
      } else {
        const entry = Collections.Entries.findOne(entryId);
        if (entry) {
          onData(null, {entry});
        } else {
          onData();
        }
      }
    };

    export const depsMapper = (context, actions) => ({
      context: () => context
    });

    export default composeAll(
      composeWithTracker(composer),
      useDeps(depsMapper)
    )(Articolo);
