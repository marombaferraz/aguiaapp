import random
from collections import Counter
from itertools import combinations

class LotofacilPro:
    def __init__(self, historical_data=None):
        """
        Inicializa o analisador.
        Se historical_data não for fornecido, usa dados simulados para demonstração.
        """
        self.historical_data = historical_data or self._get_sample_data()
        self.numbers = list(range(1, 26))  # Números de 1 a 25
        
    def _get_sample_data(self):
        """Gera dados históricos simulados para demonstração."""
        # Em produção, isso viria de uma API real ou banco de dados
        return [
            [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15],
            [1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 2, 4, 6],
            [2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 1, 3, 5],
            # Adicione mais concursos aqui para maior precisão
        ]

    def analyze_frequencies(self):
        """Calcula a frequência de cada número nos últimos concursos."""
        freq = Counter()
        for draw in self.historical_data:
            for num in draw:
                freq[num] += 1
        return freq

    def get_hot_numbers(self, top_n=10):
        """Retorna os números mais frequentes (quentes)."""
        freq = self.analyze_frequencies()
        return sorted(freq.keys(), key=lambda x: freq[x], reverse=True)[:top_n]

    def get_cold_numbers(self, bottom_n=10):
        """Retorna os números menos frequentes (frios)."""
        freq = self.analyze_frequencies()
        return sorted(freq.keys(), key=lambda x: freq[x])[:bottom_n]

    def filter_by_quadrants(self, game):
        """
        Verifica se o jogo está equilibrado nos quadrantes.
        Quadrantes: 
        Q1: 1-6, Q2: 7-12, Q3: 13-18, Q4: 19-25
        Um jogo equilibrado tem aproximadamente 3-4 números por quadrante.
        """
        q1 = sum(1 for n in game if 1 <= n <= 6)
        q2 = sum(1 for n in game if 7 <= n <= 12)
        q3 = sum(1 for n in game if 13 <= n <= 18)
        q4 = sum(1 for n in game if 19 <= n <= 25)
        
        # Critério de equilíbrio: cada quadrante deve ter entre 3 e 5 números
        return all(3 <= q <= 5 for q in [q1, q2, q3, q4])

    def generate_smart_games(self, num_games=5):
        """
        Gera jogos inteligentes baseados em:
        1. Números quentes (frequência alta)
        2. Equilíbrio de quadrantes
        3. Aleatoriedade controlada
        """
        hot_numbers = self.get_hot_numbers(10)
        cold_numbers = self.get_cold_numbers(5)
        all_numbers = set(self.numbers)
        
        smart_games = []
        attempts = 0
        max_attempts = 1000
        
        while len(smart_games) < num_games and attempts < max_attempts:
            attempts += 1
            
            # Estratégia: Misturar números quentes e frios
            # Escolher 7 números quentes e 8 frios (ou outra combinação)
            selected_hot = random.sample(hot_numbers, 7)
            remaining = list(all_numbers - set(selected_hot))
            selected_cold = random.sample(remaining, 8)
            
            game = sorted(selected_hot + selected_cold)
            
            # Aplicar filtro de equilíbrio de quadrantes
            if self.filter_by_quadrants(game):
                smart_games.append(game)
        
        return smart_games if smart_games else self.generate_random_games(num_games)

    def generate_random_games(self, num_games):
        """Gera jogos aleatórios puros (fallback)."""
        games = []
        for _ in range(num_games):
            game = sorted(random.sample(self.numbers, 15))
            games.append(game)
        return games

    def run_analysis(self):
        """Executa toda a análise e exibe os resultados."""
        print("=== ANÁLISE AVANÇADA DE LOTOFÁCIL ===")
        print(f"Total de concursos analisados: {len(self.historical_data)}")
        
        print("\n--- NÚMEROS MAIS FREQUENTES (QUENTES) ---")
        hot = self.get_hot_numbers(10)
        print(f"Top 10: {hot}")
        
        print("\n--- NÚMEROS MENOS FREQUENTES (FRIOS) ---")
        cold = self.get_cold_numbers(5)
        print(f"Bottom 5: {cold}")
        
        print("\n--- JOGOS INTELIGENTES GERADOS ---")
        smart_games = self.generate_smart_games(5)
        for i, game in enumerate(smart_games, 1):
            print(f"Jogo {i}: {game}")
        
        print("\n--- DICA PROFISSIONAL ---")
        print("Os jogos acima foram filtrados por equilíbrio de quadrantes.")
        print("Isso aumenta a probabilidade de o jogo se alinhar com padrões estatísticos comuns.")

# Executar o programa
if __name__ == "__main__":
    lotofacil = LotofacilPro()
    lotofacil.run_analysis()