# super-carnival

class Trade():
	def __init__(self, pair, lot_size, stop_loss_pips):
		self.pair = pair
		self.lot_size = lot_size
		self.stop_loss_pips = stop_loss_pips
	def calculate_risk(self):
		risk = self.lot_size * self.stop_loss_pips * 10
		return risk
	def display(self, risk):
		print(f'{self.pair} | {self.lot_size} | {self.stop_loss_pips}')
		print(f'Risk: {risk}')

trade_list = [Trade('GBPCAD', 0.20, 20),
			  Trade('GBPUSD', 0.25, 30),
			  Trade('USDZAR', 0.90, 20),
			  Trade('CADAUD', 1.00, 20)]
account_balance = float(input('What is your account balance: '))

class PortfolioMonitor():
	def __init__(self, account_balance):
		self.account_balance = account_balance
	def analyse(self, trade_list):
		total_risk = 0

		for trade in trade_list:


			risk = trade.calculate_risk()
			trade.display(risk)

			total_risk += risk
			print(total_risk)

		risk_percent = (total_risk / account_balance) * 100
		print(risk_percent, '%')

		if risk_percent > 5:
			print('Warning risk exceeds 5%')
		else:
			print('Well managed risk.')
