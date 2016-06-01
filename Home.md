**Welcome** to the ARS wiki!

    mantra  create ReS && cd ReS
    mantra g module asset
    mantra g container asset:articolo
    mantra g action asset:articolo
    mantra g container asset:rubrica
    mantra g action asset:rubrica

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

aa

    mantra g publication articoli

server/publications/articoli.js

    import {Articoli} from '/lib/collections';
    import {Meteor} from 'meteor/meteor';
    import {check} from 'meteor/check';

    export default function () {
      Meteor.publish('articolo', function (articoloId) {
        check(articoloId, String);
        const selector = {_id: articoloId};
        return Articoli.find(selector);
      });
    }

client/modules/asset/containers/articolo.js

    import {useDeps, composeAll, composeWithTracker, compose} from 'mantra-core';
    import Articolo from '../components/articolo.jsx';

    export const composer = ({context}, onData) => {
      const {Meteor, Collections} = context();
      
      if (Meteor.subscribe('articolo', articoloId).ready()) {
        const articolo = Collections.Articoli.findOne(articoloId);
        onData(null, {entry});
      } else {
        const articolo = Collections.Articoli.findOne(articoloId);
        if (entry) {
          onData(null, {articolo});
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


gg

server/publications/articoli.js

    import {Articoli} from '/lib/collections';
    import {Meteor} from 'meteor/meteor';
    import {check} from 'meteor/check';

    export default function () {
      Meteor.publish('articolo', function (articoloId) {
        check(articoloId, String);
        const selector = {_id: articoloId};
        return Articoli.find(selector);
      });

      Meteor.publish('articoli', function () {
        const selector = {};
        const options = {
          fields: {_id: 1, title: 1},
          sort: {createdAt: -1},
          limit: 10
        };
        return Articoli.find(selector, options);
      });
    }

    mantra g method articoli

    meteor remove autopublish
