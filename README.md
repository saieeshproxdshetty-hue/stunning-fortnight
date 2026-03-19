import random
import json
import os

SAVE_FILE = "dragon_rpg_save.json"

# ---------------------
# ELEMENT SYSTEM
# ---------------------
ELEMENTS = ["Normal", "Fire", "Ice", "Storm", "Shadow"]

# Define ELEMENT_MATRIX for bonuses (positive) and penalties (negative)
ELEMENT_MATRIX = {
    # Strong vs. (Attacker deals +4 damage)
    ("Fire", "Ice"): 4,
    ("Ice", "Storm"): 4,
    ("Storm", "Shadow"): 4,
    ("Shadow", "Fire"): 4,
    ("Normal", "Shadow"): 2, 

    # Weak vs. (Attacker deals -2 damage)
    ("Ice", "Fire"): -2, 
    ("Storm", "Ice"): -2, 
    ("Shadow", "Storm"): -2, 
    ("Fire", "Shadow"): -2, 
    ("Shadow", "Normal"): -2, 
}

def element_bonus(attacker, defender):
    """Calculates the elemental bonus/penalty based on the ELEMENT_MATRIX."""
    return ELEMENT_MATRIX.get((attacker.element, defender.element), 0)

# ---------------------
# DRAGON CLASS
# ---------------------
class Dragon:
    def __init__(self, name="Drako", level=1, xp=453333333, hp=666666666630, max_hp=30555555445555,
                 attack=55555555556, defense=5555552, gold=1444440, egg_ready=True, 
                 element="shadow", inventory=None):

        self.name = name
        self.level = level
        self.xp = xp
        self.hp = hp
        self.max_hp = max_hp
        self.attack = attack
        self.defense = defense
        self.gold = gold
        self.egg_ready = egg_ready
        self.element = element if element in ELEMENTS else "Normal"
        self.inventory = inventory or {"meat": 2, "scale": 0, "egg": 0}

    # Helper for Saving
    def to_dict(self):
        # We only save dragon-specific stats, not gold/inventory 
        # as those are now managed by the active dragon.
        return {k: v for k, v in self.__dict__.items() if k not in ['gold', 'inventory']}

    # Helper for Loading
    @classmethod
    def from_dict(cls, data, gold=0, inventory=None):
        # When loading, we pass shared resources (gold, inventory) separately, 
        # but in this implementation, we'll keep it simple and load all attributes.
        return cls(**data)

    def is_alive(self):
        return self.hp > 0

    def xp_to_next(self):
        return 10 + self.level * 20

    def gain_xp(self, amount):
        self.xp += amount
        print(f"🌟 Gained {amount} XP.")
        while self.xp >= self.xp_to_next():
            self.xp -= self.xp_to_next()
            self.level_up()

    def level_up(self):
        self.level += 1
        self.max_hp += 5
        self.attack += 2
        self.defense += 1
        self.hp = self.max_hp
        print(f"🎉 **{self.name}** leveled up to Level **{self.level}**!")

    def attack_roll(self):
        return random.randint(1, 6) + self.attack

    def take_damage(self, dmg):
        real = max(0, dmg - self.defense)
        self.hp = max(0, self.hp - real)
        return real

    def heal(self):
        # Healing now requires inventory from the active dragon's inventory
        # The calling function (main or encounter) must handle the inventory check.
        pass

    def lay_egg(self, shared_inventory):
        """Allows the dragon to lay an egg if egg_ready is True."""
        if not self.egg_ready:
            print(f"😴 {self.name} is not ready to lay an egg yet.")
            return False

        shared_inventory['egg'] = shared_inventory.get('egg', 0) + 1
        self.egg_ready = False
        print(f"🥚 **{self.name}** has laid a Dragon Egg! (Eggs: {shared_inventory['egg']})")
        return True

    def hatch_egg(self, parent_inventory):
        """Hatches an egg, giving the baby dragon inherited element and stat variance."""
        if parent_inventory.get('egg', 0) < 1:
            print("You have no eggs to hatch!")
            return None

        parent_inventory['egg'] -= 1
        
        # --- 1. Determine Baby's Element (Inheritance Chance) ---
        parent_element = self.element
        possible_elements = [e for e in ELEMENTS if e != "Normal"]
        baby_element = "Normal"

        if possible_elements:
            if random.random() < 0.6 and parent_element != "Normal":
                baby_element = parent_element
                print(f"🧬 The baby inherited the **{parent_element}** element!")
            else:
                baby_element = random.choice(possible_elements)
                print(f"🧬 The baby mutated into a **{baby_element}** element!")

        # --- 2. Determine Baby's Level and Base Stats (Variance) ---
        new_level = max(1, self.level + random.randint(-2, 1)) 
        
        hp_variance = random.randint(-5, 5) 
        atk_variance = random.randint(-1, 2)
        def_variance = random.randint(-1, 1)

        base_max_hp = 25 + 5 * new_level + hp_variance
        base_attack = 4 + 2 * new_level + atk_variance
        base_defense = 1 + 1 * new_level + def_variance
        
        base_max_hp = max(10, base_max_hp)
        base_attack = max(1, base_attack)
        base_defense = max(0, base_defense)

        # --- 3. Create New Dragon ---
        baby_name = random.choice(["Pyro", "Frost", "Bolt", "Shade", "Terra", "Gale"]) + "-Wing"

        new_dragon = Dragon(
            name=baby_name, 
            level=new_level, 
            hp=base_max_hp, 
            max_hp=base_max_hp, 
            attack=base_attack, 
            defense=base_defense, 
            element=baby_element,
            egg_ready=True
        )
        print(f"🥚 A {baby_element} dragon hatched: **{new_dragon.name}** (Lv{new_dragon.level})!")
        print(f"   Stats: HP:{new_dragon.max_hp}, ATK:{new_dragon.attack}, DEF:{new_dragon.defense}")
        return new_dragon

    def status(self):
        egg_status = "READY" if self.egg_ready else "COOLDOWN"
        return (f"🐉 **{self.name}** ({self.element}) Lv{self.level} | "
                f"HP:**{self.hp}/{self.max_hp}** | ATK:{self.attack} | DEF:{self.defense} | Egg Status: {egg_status}")


# ---------------------
# ENEMY CLASS (Remains the same)
# ---------------------
class Enemy:
    def __init__(self, name, hp, attack, defense, xp_reward, gold_reward, element="Normal"):
        self.name = name
        self.hp = hp
        self.max_hp = hp
        self.attack = attack
        self.defense = defense
        self.xp_reward = xp_reward
        self.gold_reward = gold_reward
        self.element = element if element in ELEMENTS else "Normal"

    def is_alive(self): return self.hp > 0
    def attack_roll(self): return random.randint(1, 6) + self.attack
    def take_damage(self, dmg):
        real = max(0, dmg - self.defense)
        self.hp -= real
        return real
    def status(self):
        return f"A **{self.element} {self.name}** (HP:{self.hp}/{self.max_hp})"


# ---------------------
# SAVING & LOADING (Updated to handle list of dragons and shared inventory)
# ---------------------
def save_game(dragons, active_idx, gold, inventory):
    data = {
        "dragons": [d.to_dict() for d in dragons],
        "active_dragon_index": active_idx,
        "gold": gold,
        "inventory": inventory
    }
    with open(SAVE_FILE, "w") as f:
        json.dump(data, f, indent=4)
    print("💾 Game Saved!")


def load_game():
    if not os.path.exists(SAVE_FILE):
        return None, None, None, None # dragons, active_idx, gold, inventory
    try:
        with open(SAVE_FILE, "r") as f:
            data = json.load(f)
            dragons = [Dragon.from_dict(d) for d in data.get("dragons", [])]
            active_idx = data.get("active_dragon_index", 0)
            gold = data.get("gold", 10)
            inventory = data.get("inventory", {"meat": 2, "scale": 0, "egg": 0})
            
            if not dragons: # Handle corrupted list
                return None, None, None, None
                
            print("Loaded your party and resources!")
            return dragons, active_idx, gold, inventory
            
    except json.JSONDecodeError:
        print("Error loading save file (corrupted JSON). Starting new game.")
        if os.path.exists(SAVE_FILE): os.remove(SAVE_FILE)
        return None, None, None, None
    except Exception as e:
        print(f"An unexpected error occurred during loading: {e}. Starting new game.")
        return None, None, None, None

# ---------------------
# CRAFTING & SHOP
# ---------------------
def craft_armor(dr, inventory):
    cost = 5
    if inventory.get("scale", 0) < cost:
        print("❌ Not enough scales!")
        return
    inventory["scale"] -= cost
    dr.defense += 2
    print("🛡️ You crafted armor! Defense **+2**!")
    print(f"**{dr.name}**'s Defense is now **{dr.defense}**.")

def buy_meat(gold, inventory):
    cost = 2
    if gold[0] >= cost:
        gold[0] -= cost
        inventory["meat"] = inventory.get("meat", 0) + 1
        print(f"🥩 You bought a piece of meat for **{cost}** Gold! (Remaining Gold: {gold[0]})")
        return True
    else:
        print("❌ Not enough gold!")
        return False
        
def use_meat(dr, inventory):
    if inventory.get("meat", 0) > 0:
        inventory["meat"] -= 1
        heal_amount = random.randint(8, 12) + dr.level
        dr.hp = min(dr.max_hp, dr.hp + heal_amount)
        print(f"🥩 {dr.name} eats meat and heals **{heal_amount}** HP! (Meat left: {inventory['meat']})")
    else:
        print("❌ No meat left!")


# ---------------------
# ENEMY GENERATION (Remains the same)
# ---------------------
WORLDS = ["Forest", "Volcano", "Tundra", "Sky", "Underworld"]
current_world = 0

def create_enemy():
    enemy_types = {
        "Forest": ["Goblin", "Wild Wolf", "Giant Spider"],
        "Volcano": ["Lava Golem", "Fire Bat", "Salamander"],
        "Tundra": ["Frost Giant", "Ice Wolf", "Blizzard Elemental"],
        "Sky": ["Gargoyle", "Harpy", "Storm Elemental"],
        "Underworld": ["Wraith", "Shadow Demon", "Vampire Bat"]
    }
    
    world_name = WORLDS[current_world % len(WORLDS)]
    base_level = current_world * 2 + 1
    enemy_level = max(1, base_level + random.randint(-1, 1))

    name = random.choice(enemy_types.get(world_name, enemy_types["Forest"]))

    # Stats scale with its level
    hp = 10 + enemy_level * 5
    atk = 3 + enemy_level * 1
    dfn = enemy_level // 2
    xp = 5 + enemy_level * 3
    gold = 3 + enemy_level * 2
    
    world_elements = {
        "Forest": ["Normal"], "Volcano": ["Fire"], "Tundra": ["Ice"], 
        "Sky": ["Storm"], "Underworld": ["Shadow"]
    }
    element_pool = world_elements.get(world_name, ["Normal"])
    
    if random.random() < 0.2: 
        element = random.choice(ELEMENTS)
    else:
        element = random.choice(element_pool)
        
    return Enemy(f"Lv{enemy_level} {name}", hp, atk, dfn, xp, gold, element)


# ---------------------
# FIGHT ENCOUNTER
# ---------------------
def encounter(dr, gold_ref, inventory):
    e = create_enemy()
    print(f"\n⚠️ Encountered {e.status()}!\n")

    while dr.is_alive() and e.is_alive():
        print(f"**{dr.name}** HP:{dr.hp}/{dr.max_hp} | **{e.name}** HP:{e.hp}/{e.max_hp}")
        print("1. Bite  2. Claw  3. Use Meat (Heal)")
        choice = input("Choose: ")

        if choice in ('1', '2'):
            dr_bonus = element_bonus(dr, e)
            base_dmg = dr.attack_roll()
            
            if choice == '2':
                base_dmg += 2
                move_name = "Claw"
            else:
                move_name = "Bite"
            
            total_dmg = base_dmg + dr_bonus
            dmg_dealt = e.take_damage(total_dmg)
            
            bonus_text = ""
            if dr_bonus > 0:
                bonus_text = f" 🔥 It's super effective! (+{dr_bonus} bonus)"
            elif dr_bonus < 0:
                bonus_text = f" 🧊 It's not very effective. ({dr_bonus} penalty)"
            
            print(f"**{dr.name}** uses {move_name} for **{dmg_dealt}** damage!{bonus_text}")

        elif choice == '3':
            # Use the dedicated heal function with shared inventory
            use_meat(dr, inventory)
            continue # Don't let the enemy attack if dragon is healing

        else:
            print("Invalid action.")
            continue

        if e.is_alive():
            e_bonus = element_bonus(e, dr)
            e_total_dmg = e.attack_roll() + e_bonus
            dmg_taken = dr.take_damage(e_total_dmg)
            
            e_bonus_text = ""
            if e_bonus > 0:
                e_bonus_text = f" 🔥 It's super effective! (+{e_bonus} bonus)"
            elif e_bonus < 0:
                e_bonus_text = f" 🧊 It's not very effective. ({e_bonus} penalty)"
            
            print(f"The **{e.name}** hits you for **{dmg_taken}** damage!{e_bonus_text}")


    # --- Combat End Results ---
    if dr.is_alive():
        print("\n🏆 **VICTORY!**")
        dr.gain_xp(e.xp_reward)
        gold_ref[0] += e.gold_reward # Update gold reference
        
        scale_drop_chance = 0.7 + (e.xp_reward / 30)
        gained_scales = 0
        if random.random() < scale_drop_chance:
            gained_scales = random.randint(1, 2)
            inventory["scale"] += gained_scales
            
        egg_drop_chance = 0.05
        if random.random() < egg_drop_chance:
            inventory["egg"] = inventory.get("egg", 0) + 1
            print("🥚 You found a **Dragon Egg**!")
        
        print(f"You gained **{e.xp_reward}** XP, **{e.gold_reward}** Gold, and **{gained_scales}** scales!")
    else:
        print("\n💀 **DEFEAT!**")
        print(f"**{dr.name}** fainted... Resting to recover...")
        dr.hp = max(1, dr.max_hp // 2)


# ---------------------
# GAME LOOP HELPERS
# ---------------------
def reset_cooldown(dragon):
    """Resets the egg_ready flag randomly after a successful action."""
    if not dragon.egg_ready and random.random() < 0.3:
        dragon.egg_ready = True
        print("\n✨ Your dragon is ready to lay an egg again!")


# ---------------------
# GAME LOOP (Updated for Dragon Team Management)
# ---------------------
def main():
    # Load game now returns a list of dragons, active index, gold, and inventory
    dragons, active_idx, gold, inventory = load_game()

    if not dragons:
        name = input("Name your dragon: ")
        initial_element = random.choice(ELEMENTS)
        dr = Dragon(name=name, element=initial_element)
        dragons = [dr]
        active_idx = 0
        # Gold and Inventory are now shared resources (using list/dict to pass by reference)
        gold = [10] 
        inventory = {"meat": 2, "scale": 0, "egg": 0}
        print(f"Welcome, **{dr.name}**! Your element is **{initial_element}**.")
    else:
        # Use a list of size 1 for mutable Gold reference
        gold = [gold]

    while True:
        # The currently active dragon
        dr = dragons[active_idx]
        
        print("\n=== 🐲 DRAGON RPG MENU ===")
        print(f"Active Dragon: #{active_idx + 1} / {len(dragons)}")
        print(f"Shared Resources: Gold: {gold[0]} | Eggs: {inventory.get('egg', 0)}")
        print("---------------------------")
        print(dr.status())
        print("---------------------------")
        print("1. Explore (Fight)")
        print("2. Inventory & Crafting")
        print("3. Lay an Egg (Cooldown)")
        print("4. Hatch an Egg")
        print("5. Switch Dragon") # NEW OPTION
        print("6. Save Game")
        print("7. Quit")

        c = input("Choose action: ")

        if c == '1':
            if dr.is_alive():
                encounter(dr, gold, inventory)
                reset_cooldown(dr)
            else:
                print(f"❌ **{dr.name}** is fainted and cannot explore!")
        
        elif c == '2':
            print("\n--- INVENTORY & CRAFTING ---")
            print(f"Meat: {inventory.get('meat', 0)} | Scales: {inventory.get('scale', 0)}")
            print("\nCRAFTING/SHOP OPTIONS:")
            print("A. Craft Armor (+2 DEF) - Cost: 5 scales (Applies to current dragon)")
            print("B. Buy Meat (+1 HP item) - Cost: 2 Gold")
            print("R. Return to Menu")
            s = input("Choose crafting option: ").lower()
            
            if s == 'a':
                craft_armor(dr, inventory)
            elif s == 'b':
                buy_meat(gold, inventory)
            elif s == 'r':
                continue
            else:
                print("Invalid crafting choice!")

        elif c == '3':
            dr.lay_egg(inventory)
        
        elif c == '4':
            new_dragon = dr.hatch_egg(inventory)
            if new_dragon:
                dragons.append(new_dragon)
        
        elif c == '5': # NEW: Switch Dragon
            print("\n--- DRAGON TEAM ---")
            for i, d in enumerate(dragons):
                active_mark = " (Active)" if i == active_idx else ""
                print(f"{i+1}. {d.name} ({d.element}) Lv{d.level} | HP:{d.hp}/{d.max_hp}{active_mark}")
            
            choice = input(f"Enter number (1-{len(dragons)}) to switch, or press Enter to cancel: ")
            
            try:
                new_idx = int(choice) - 1
                if 0 <= new_idx < len(dragons):
                    active_idx = new_idx
                    print(f"✅ Switched active dragon to **{dragons[active_idx].name}**!")
                elif choice:
                    print("Invalid selection.")
            except ValueError:
                if choice:
                    print("Invalid input.")
                pass # Cancelled
        
        elif c == '6':
            save_game(dragons, active_idx, gold[0], inventory)
        
        elif c == '7':
            save_game(dragons, active_idx, gold[0], inventory)
            print("👋 Goodbye! See you soon.")
            break
        
        else:
            print("Invalid choice!")


if __name__ == '__main__':
    main()
    
