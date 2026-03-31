import React, { Component } from 'react';
import {
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
  Image,
  Alert
} from 'react-native';

import AsyncStorage from '@react-native-async-storage/async-storage';

class App extends Component{

  constructor(props){
    super(props);
    this.state = {
      textoFrase: '',
      img: require('./src/biscoito.png'),
    };

    this.quebraBiscoito = this.quebraBiscoito.bind(this);

    this.frases = [
      'A sorte favorece a mente preparada.', 
      'Seu esforço de hoje será o seu sucesso de amanhã.', 
      'Grandes jornadas começam com um pequeno passo.', 
      'A paciência é uma árvore de raiz amarga, mas de frutos doces.',
      'Não espere por oportunidades, crie-as.',
      'Sua coragem é maior do que qualquer desafio.',
      'O melhor momento para começar foi ontem. O segundo melhor é agora.',
      'Seja a mudança que você deseja ver no mundo.',
      'A persistência é o caminho do êxito.',
      'Acredite: algo maravilhoso está prestes a acontecer.'
    ];
  }

  async quebraBiscoito(){

    const agora = new Date().getTime();

    const ultimoHorario = await AsyncStorage.getItem('ultimo_biscoito');

    if(ultimoHorario !== null){
      const diferenca = agora - parseInt(ultimoHorario);
      const seisHoras = 6 * 60 * 60 * 1000;

      if(diferenca < seisHoras){

        const tempoRestante = seisHoras - diferenca;

        const horas = Math.floor(tempoRestante / (1000 * 60 * 60));
        const minutos = Math.floor((tempoRestante % (1000 * 60 * 60)) / (1000 * 60));

        Alert.alert(
          'Espere um pouco ⏳',
          Você só pode abrir outro biscoito em ${horas}h ${minutos}min
        );

        return;
      }
    }

    // Sorteia frase
    let numeroAleatorio = Math.floor(Math.random() * this.frases.length );

    this.setState({
      textoFrase: '"' + this.frases[numeroAleatorio] + '"',
      img: require('./src/biscoitoAberto.png')
    });

    // Salva o horário atual
    await AsyncStorage.setItem('ultimo_biscoito', agora.toString());
  }

  render(){
    return(
      <View style={styles.container}> 
      
        <Image
          source={this.state.img}
          style={styles.img}
        />

        <Text style={styles.textoFrase}>
          {this.state.textoFrase}
        </Text>

        <TouchableOpacity style={styles.botao} onPress={this.quebraBiscoito}>
          <View style={styles.btnArea}>
            <Text style={styles.btnTexto}>Quebrar Biscoito</Text>
          </View>
        </TouchableOpacity>  

      </View>    
    );
  }
}

const styles = StyleSheet.create({
  container:{
    flex:1,
    alignItems: 'center',
    justifyContent: 'center'
  },
  img:{
    width: 250,
    height: 250,
  },
  textoFrase:{
    fontSize: 20,
    color: '#dd7b22',
    margin: 30,
    fontStyle: 'italic',
    textAlign: 'center'
  },
  botao:{
    width: 230,
    height: 50,
    borderWidth: 2,
    borderColor: '#dd7b22',
    borderRadius: 25 
  },
  btnArea:{
    flex:1,
    flexDirection: 'row',
    justifyContent: 'center',
    alignItems: 'center'
  },
  btnTexto:{
    fontSize: 18,
    fontWeight: 'bold',
    color: '#dd7b22'
  }
});

export default App;
