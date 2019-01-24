Welcome to the MultiAgent-ImitationLearning wiki!
by Nathaniel, Zikai Wei

# 1. Abbreviation and Terms
For details, see [FIFA2002](http://www.cheatcc.com/pc/sg/fifa_2002.txt)   

  Positional Abbreviations:

    Defensive:

          GK        Goalkeeper
          SW        Sweeper
          RWB       Right Wing Back
          RB        Right back
          RCB       Right center back
          CB        Center back
          LCB       Left center back
          LB        Left back
          LWB       Left Wing Back

    Midfielders:

          RDM       Right defensive midfield
          RCDM      Right center defensive midfield
          CDM       Center defensive midfield
          LCDM      Left center defensive midfield
          LDM       Left defensive midfield
          RWM       Right Wing Midfield
          RM        Right midfield
          RCM       Right center midfield
          CM        Center Midfield
          LCM       Left center midfield
          LM        Left midfield
          LWM       Left Wing Midfield
          RAM       Right attacking midfield
          RCAM      Right center attacking midfield
          CAM       Center attacking midfield
          LCAM      Left center attacking midfield
          LAM       Left attacking midfield

    Forwards:

          RF        Right forward
          CF        Center forward
          LF        Left forward
          RS        Right Striker
          ST        Striker
          LS        Left Striker


# 2. Import data
picklefile=open('train_data.pkl','rb')
data=pickle.load(picklefile,encoding='latin-1')

with open('train_data.pkl','rb') as f:
    data = pickle.load(f,encoding='latin-1')