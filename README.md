# T20-World-Cup
ICC T20 Tournament Management system
class Team:
    def __init__(self, team_name, captain, batsmen, bowlers, all_rounders):
        self.team_name = team_name
        self.captain = captain
        self.batsmen = batsmen
        self.bowlers = bowlers
        self.all_rounders = all_rounders

class MatchRecord(Team):
    def __init__(self, team_name, captain, batsmen, bowlers, all_rounders):
        super().__init__(team_name, captain, batsmen, bowlers, all_rounders)
        self.matches = []
        self.players = []

    def add_player_to_list(self, player_obj):
        self.players.append(player_obj)

class Player:
    def __init__(self, player_id, player_name, team_name):
        self.player_id = player_id
        self.player_name = player_name
        self.team_name = team_name

class TournamentSystem:
    def __init__(self):
        self.teams = {}

    def add_team(self, name=None):
        try:
            if name is None:
                name = input("Enter Team Name: ")
                cap = input("Enter Captain Name: ")
                bat = int(input("No. of Batsmen: "))
                bow = int(input("No. of Bowlers: "))
                ar = int(input("No. of All-rounders: "))
            else:
                cap, bat, bow, ar = "TBD", 5, 5, 1
           
            if name in self.teams:
                raise RuntimeError("Team already exists!")
               
            self.teams[name] = MatchRecord(name, cap, bat, bow, ar)
            print(f"Team {name} added successfully.")
        except ValueError:
            print("Error: Invalid number format.")

    def add_player(self):
        try:
            t_name = input("Enter Team Name to add player: ")
            if t_name not in self.teams:
                raise KeyError("Team not found.")
            p_id = input("Enter Player ID: ")
            p_name = input("Enter Player Name: ")
           
            new_player = Player(p_id, p_name, t_name)
            self.teams[t_name].add_player_to_list(new_player)
            print("Player added.")
        except KeyError as e:
            print(f"Error: {e}")

    def add_match_record(self):
        try:
            t_name = input("Enter Team Name: ")
            if t_name not in self.teams:
                raise KeyError("Team not found.")
           
            opp = input("Opponent Team: ")
            runs = int(input("Runs Scored: "))
            res = input("Result (Win/Loss): ")
            date = input("Match Date (DD-MM-YYYY): ")
           
            match_data = {"opp": opp, "runs": runs, "res": res, "date": date}
            self.teams[t_name].matches.append(match_data)
            print("Match record added.")
        except (KeyError, ValueError) as e:
            print(f"Error: {e}")

    def display_match_records(self):
        t_name = input("Enter Team Name: ")
        if t_name in self.teams:
            team = self.teams[t_name]
            print(f"\n--- {t_name} Records ---")
            print(f"Captain: {team.captain} | Squad: {team.batsmen} Bat, {team.bowlers} Bow")
            print("Matches:")
            for m in team.matches:
                print(f"Date: {m['date']} | vs {m['opp']} | Runs: {m['runs']} | {m['res']}")
            print("Players:")
            for p in team.players:
                print(f"ID: {p.player_id}, Name: {p.player_name}")
        else:
            print("Team not found.")

    def menu(self):
        while True:
            print("\n1. Add Team\n2. Add Player\n3. Add Match Record\n4. Display Records\n5. Exit")
            choice = input("Select Option: ")
            try:
                if choice == '1': self.add_team()
                elif choice == '2': self.add_player()
                elif choice == '3': self.add_match_record()
                elif choice == '4': self.display_match_records()
                elif choice == '5': break
                else: print("Invalid Choice.")
            except Exception as e:
                print(f"Unexpected Error: {e}")

if __name__ == "__main__":
    icc_system = TournamentSystem()
    icc_system.menu()
