public class VueMorpion extends JPanel implements ActionListener {
	private ModeleMorpion jeu;
	private JButton but1, but2, but3, but4, but5, but6, but7, but8, but9;
	
	public VueMorpion (){
		jeu = new ModeleMorpion ();
		
		while (jeu.casesAlignees(1,1) == false || jeu.casesAlignees(0,0) == false || jeu.casesAlignees(2,2) == false){
			//structure de la fenetre
			this.setLayout(new BorderLayout ());
			JPanel pNord = new JPanel ();
			this.add(pNord, BorderLayout.NORTH);
			JPanel pCentre = new JPanel();
			this.add(pCentre, BorderLayout.CENTER);
			//zone South
			this.add(new JLabel(" "), BorderLayout.SOUTH);
			//zone North
			pNord.setLayout(new GridLayout(1,2));
			pNord.add(new JButton("effacer"));
			pNord.add(new JLabel ("Joueur1"));
			//zone Center
			pCentre.setLayout(new GridLayout (3,3));
			/*ControleurMorpion ecouteur = new ControleurMorpion (this);*/
			
			but1 = new JButton();
			but1.addActionListener(this);
			pCentre.add(but1);
			but2 = new JButton();
			but2.addActionListener(this);
			pCentre.add(but2);
			but3 = new JButton();
			but3.addActionListener(this);
			pCentre.add(but3);
			but4 = new JButton();
			but4.addActionListener(this);
			pCentre.add(but4);
			but5 = new JButton();
			but5.addActionListener(this);
			pCentre.add(but5);
			but6 = new JButton();
			but6.addActionListener(this);
			pCentre.add(but6);
			but7 = new JButton();
			but7.addActionListener(this);
			pCentre.add(but7);
			but8 = new JButton();
			but8.addActionListener(this);
			pCentre.add(but8);
			but9 = new JButton();
			but9.addActionListener(this);
			pCentre.add(but9);
		}
	}

	public void actionPerformed (ActionEvent e){
		Object source = e.getSource();
		
		if(source == but1){
			this.jeu.setValeurCase(0,0, null);
		}
		if(source == but2){

		}
		if(source == but3){

		}
		if(source == but4){

		}
		if(source == but5){

		}
		if(source == but6){

		}
		if(source == but7){

		}
		if(source == but8){

		}
		if(source == but9){

		}
	}

}
