using System;
using System.Collections.Generic;
using System.IO;                  
using System.Linq;                

namespace CampusCafeApp // NOTE: Campus Cafe
{
    class Program
    {
        // --- Configuration (Constants and Global Data) ---
        private const double TaxRate = 0.095;
        private const string DiscountCode = "STUDENT10";
        private const double DiscountRate = 0.10;
        private const string CafeName = "Campus Café";
        private const string CartFilePath = "cart.txt";

        private static bool discountApplied = false;

        // Parallel Lists (Shared Cart Data)
        private static List<string> itemNames = new List<string>();
        private static List<double> itemPrices = new List<double>();
        private static List<int> itemQuantities = new List<int>();

        // --- Core Methods ---

        private static void ShowBanner()
        {
            Console.WriteLine(new string('=', 40));
            Console.WriteLine($"{CafeName} - Tax Rate: {TaxRate:P1}"); 
            Console.WriteLine(new string('=', 40));
        }

        private static void AddItem(string name, double price, int qty)
        {
            if (string.IsNullOrWhiteSpace(name) || price <= 0 || qty <= 0)
            {
                Console.WriteLine("Invalid item. Name must not be empty, and price/quantity must be positive.");
                return;
            }
            itemNames.Add(name); 
            itemPrices.Add(price);
            itemQuantities.Add(qty);
            Console.WriteLine($"Added: {name} x {qty} @ ${price:C2}");
        }

        private static void ViewCart()
        {
            Console.WriteLine("--- Current Cart ---");
            if (itemNames.Count == 0)
            {
                Console.WriteLine("The cart is empty.");
                return;
            }
            
            double subtotal = 0;
            for (int i = 0; i < itemNames.Count; i++)
            {
                double lineTotal = itemPrices[i] * itemQuantities[i];
                subtotal += lineTotal;
                Console.WriteLine($"{i + 1}) {itemNames[i]} ${itemPrices[i]:C2} x{itemQuantities[i]} = ${lineTotal:C2}");
            }
            Console.WriteLine($"Subtotal: ${subtotal:C2}");

            if (itemNames.Count > 0)
            {
                double avgLineTotal = subtotal / itemNames.Count; 
                double maxPrice = itemPrices.Max();
                int maxIndex = itemPrices.IndexOf(maxPrice);
                
                Console.WriteLine($"Average line total: ${avgLineTotal:C2}");
                Console.WriteLine($"Most expensive item: {itemNames[maxIndex]} @ ${maxPrice:C2}");
            }
        }

        private static void RemoveItem(int index)
        {
            if (index < 1 || index > itemNames.Count)
            {
                Console.WriteLine("Invalid item number.");
                return;
            }
            
            string removedName = itemNames[index - 1]; 
            itemNames.RemoveAt(index - 1); 
            itemPrices.RemoveAt(index - 1);
            itemQuantities.RemoveAt(index - 1);
            Console.WriteLine($"Removed: {removedName}");
        }

        // --- Calculation Methods ---

        private static double ComputeSubtotal()
        {
            double subtotal = 0.0;
            for (int i = 0; i < itemNames.Count; i++)
            {
                subtotal += itemPrices[i] * itemQuantities[i];
            }
            return subtotal;
        }

        private static double ComputeTax(double subtotal, double taxRate)
        {
            return subtotal * taxRate;
        }

        private static double ApplyDiscount(double subtotal, string code)
        {
            if (code == DiscountCode && !discountApplied) 
            {
                discountApplied = true;
                return subtotal * DiscountRate;
            }
            return 0.0;
        }

        private static void Checkout()
        {
            if (itemNames.Count == 0)
            {
                Console.WriteLine("The cart is empty! Nothing to check out.");
                return;
            }
            
            double subtotal = ComputeSubtotal();
            Console.WriteLine($"Cart subtotal: ${subtotal:C2}");

            Console.Write("Enter discount code (or press Enter): ");
            string code = Console.ReadLine().Trim(); 
            
            double discount = ApplyDiscount(subtotal, code);
            double tax = ComputeTax(subtotal - discount, TaxRate);
            double total = subtotal - discount + tax;

            Console.WriteLine("--- RECEIPT ---");
            Console.WriteLine($"Subtotal: ${subtotal:C2}");
            Console.WriteLine($"Discount: -${discount:C2}");
            Console.WriteLine($"Tax: ${tax:C2}");
            Console.WriteLine($"TOTAL: ${total:C2}");
            Console.WriteLine($"Thank you for visiting {CafeName}!");

            itemNames.Clear();
            itemPrices.Clear();
            itemQuantities.Clear();
            discountApplied = false;
        }
        
        // --- File I/O Methods (Save and Load Cart) ---

        private static void SaveCart()
        {
            try 
            {
                using (StreamWriter sw = new StreamWriter(CartFilePath, false))
                {
                    for (int i = 0; i < itemNames.Count; i++)
                    {
                        string line = $"{itemNames[i]},{itemPrices[i]},{itemQuantities[i]}";
                        sw.WriteLine(line); 
                    }
                }
                Console.WriteLine($"\n✅ Cart saved successfully to {CartFilePath}!");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"\n❌ Error saving cart: {ex.Message}");
            }
        }

        private static void LoadCart()
        {
            if (!File.Exists(CartFilePath))
            {
                Console.WriteLine($"\n⚠️ No saved cart found at {CartFilePath}.");
                return;
            }

            try
            {
                itemNames.Clear();
                itemPrices.Clear();
                itemQuantities.Clear();
                discountApplied = false;

                string[] lines = File.ReadAllLines(CartFilePath); 

                foreach (string line in lines)
                {
                    string[] parts = line.Split(','); 
                    
                    if (parts.Length == 3)
                    {
                        string name = parts[0];
                        double price = double.Parse(parts[1]); 
                        int qty = int.Parse(parts[2]);

                        itemNames.Add(name);
                        itemPrices.Add(price);
                        itemQuantities.Add(qty);
                    }
                }
                Console.WriteLine($"\n✅ Cart loaded successfully from {CartFilePath}!");
                ViewCart();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"\n❌ Error loading cart: {ex.Message}");
            }
        }

        // --- Main Execution Loop ---

        private static void MainMenu()
        {
            while (true)
            {
                Console.WriteLine("\n--- Main Menu ---");
                Console.WriteLine("1) Add item\n2) View cart\n3) Remove item\n4) Checkout\n5) Save cart\n6) Load cart\n7) Quit");
                Console.Write("Choose: ");
                
                string choice = Console.ReadLine().Trim();
                
                if (choice == "1")
                {
                    Console.Write("Item name: ");
                    string name = Console.ReadLine().Trim();

                    Console.Write("Item price: ");
                    double price = 0;
                    if (!double.TryParse(Console.ReadLine(), out price)) 
                    {
                        Console.WriteLine("Invalid price input. Must be a number.");
                        continue;
                    }

                    Console.Write("Quantity: ");
                    int qty = 0;
                    if (!int.TryParse(Console.ReadLine(), out qty)) 
                    {
                        Console.WriteLine("Invalid quantity input. Must be a whole number.");
                        continue;
                    }
                    AddItem(name, price, qty);
                }
                else if (choice == "2")
                {
                    ViewCart();
                }
                else if (choice == "3")
                {
                    Console.Write("Enter item number to remove: ");
                    int index = 0;
                    if (int.TryParse(Console.ReadLine(), out index))
                    {
                        RemoveItem(index);
                    } else {
                        Console.WriteLine("Invalid item number input.");
                    }
                }
                else if (choice == "4")
                {
                    Checkout();
                }
                else if (choice == "5")
                {
                    SaveCart();
                }
                else if (choice == "6")
                {
                    LoadCart();
                }
                else if (choice == "7")
                {
                    Console.WriteLine("Goodbye!");
                    break; 
                }
                else
                {
                    Console.WriteLine("Invalid choice. Please select 1-7.");
                }
            }
        }

        // Program entry point
        static void Main(string[] args)
        {
            ShowBanner();
            MainMenu();
        }
    }
}
